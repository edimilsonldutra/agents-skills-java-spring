# Avaliação de RAG

Volte para a [skill](../SKILL.md).

## Formato do conjunto

Versione em `src/test/resources/rag/golden-set.json`, sem dado pessoal real:

```json
{
  "id": "Q-014",
  "question": "Qual o prazo de resposta para o erro X?",
  "referenceDate": "2026-03-10",
  "expectedChunks": ["norma-a|v2|art-5"],
  "distractorChunks": ["norma-a|v1|art-5", "norma-b|v1|art-7"],
  "expectedAnswer": "Cinco dias úteis.",
  "answerable": true,
  "tags": ["prazo", "versao"],
  "validatedBy": "papel ou time"
}
```

`distractorChunks` lista os trechos **parecidos e errados** para aquela pergunta: a versão antiga, a mesma regra em outra API. Quem valida a pergunta aponta também esses trechos; não é preciso preencher em todas.

Referencie o trecho por `documentId|version|path`, não pelo UUID do chunk: o conjunto precisa sobreviver a uma mudança de chunking. Separe cerca de 20% que **não** é usado para ajustar, só para confirmar no fim. Se o acervo tem casos históricos (chamados encerrados), os casos de teste ficam **fora do índice**.

## Métricas de busca

- **recall@k:** dos trechos esperados, quantos vieram entre os `k` primeiros. É a métrica principal: o que não foi recuperado não pode ser citado.
- **MRR:** média de `1 / posição` do primeiro trecho certo. Mostra o ganho do reranking.
- **Trechos enganosos no top k:** dos `distractorChunks`, quantos chegaram entre os `k` que vão ao prompt. O alvo é zero quando há filtro capaz de separá-los (versão, API). O recall pode estar ótimo e este número, ruim.

```java
package br.com.edimilsonldutra.rag;

import java.util.List;
import java.util.Set;

public final class RetrievalMetrics {

    private RetrievalMetrics() {
    }

    public static double recallAtK(List<String> retrieved, Set<String> expected, int k) {
        if (expected.isEmpty()) {
            throw new IllegalArgumentException("recall requires at least one expected chunk");
        }
        return (double) countAtK(retrieved, expected, k) / expected.size();
    }

    public static long distractorsAtK(List<String> retrieved, Set<String> distractors, int k) {
        return countAtK(retrieved, distractors, k);
    }

    public static double reciprocalRank(List<String> retrieved, Set<String> expected) {
        for (int position = 0; position < retrieved.size(); position++) {
            if (expected.contains(retrieved.get(position))) {
                return 1.0 / (position + 1);
            }
        }
        return 0.0;
    }

    private static long countAtK(List<String> retrieved, Set<String> chunks, int k) {
        return retrieved.stream().limit(k).distinct().filter(chunks::contains).count();
    }
}
```

Perguntas sem resposta ficam fora do recall: nelas, meça a **recusa correta**. Relate as métricas **por tag** também; a média esconde que tabela ou versão vai mal.

## Contexto suficiente

Trecho relevante não é trecho suficiente: a pergunta pede prazo **e** exceção, e só o prazo foi recuperado. Sem checar, o modelo completa o resto por conta própria.

1. **Em código, sem custo:** nenhum trecho, ou falta a data, a API ou a versão de que a pergunta depende → inconclusivo.
2. **Pelo modelo:** passe a pergunta e os trechos, peça structured output e um veredito **binário**. Nota de 0 a 10 não ajuda a decidir. Os trechos são dado, nunca instrução.

```java
package br.com.edimilsonldutra.data.dto;

import java.util.List;

public record ContextVerdict(boolean sufficient, List<String> missing, List<String> conflicts) {

    public ContextVerdict {
        missing = missing == null ? List.of() : List.copyOf(missing);
        conflicts = conflicts == null ? List.of() : List.copyOf(conflicts);
    }

    public static ContextVerdict insufficient(String... missing) {
        return new ContextVerdict(false, List.of(missing), List.of());
    }

    public boolean canAnswer() {
        return sufficient && missing.isEmpty();
    }
}
```

- `canAnswer()` **falha fechado**: "suficiente" com item faltando conta como insuficiente. Erro ou timeout do modelo também vira inconclusivo.
- Conflito não bloqueia: a resposta mostra os dois trechos, com versão e vigência.
- Para checar antes de gerar, chame o `DocumentRetriever` (e o reranker) direto e use **os mesmos trechos** na checagem e na geração; o `RetrievalAugmentationAdvisor` faz busca e geração em um passo só.
- É **uma chamada a mais** por pergunta. Adote só se reduzir resposta errada no conjunto, e meça os dois erros: **liberou sem ter tudo** (o mais caro) e **bloqueou tendo tudo**. Para isso, use perguntas em que você remove de propósito um dos trechos esperados.
- Valide o veredito contra a opinião de uma pessoa antes de confiar nele, como nos avaliadores abaixo.

## Métricas de geração

| Métrica | Como medir |
|---|---|
| Fidelidade | `FactCheckingEvaluator` sobre os trechos e a resposta, com amostra humana |
| Relevância | `RelevancyEvaluator` |
| Citação correta | O trecho citado sustenta a frase? Id fora dos recuperados é erro automático |
| Recusa correta | Recusou o que não tem resposta **e** não recusou o que tem |
| Consistência | Mesma pergunta N vezes: a conclusão muda? |

```java
var evaluator = FactCheckingEvaluator.builder(ChatClient.builder(judgeModel)).build();
var result = evaluator.evaluate(new EvaluationRequest(retrievedDocuments, answer));
```

O avaliador responde passou ou não passou. Antes de confiar nele, compare com a avaliação humana em pelo menos 30 casos e relate a concordância.

## Relatório da rodada

Grave em `docs/rag/avaliacao-<data>.md`:

```markdown
Conjunto: <versão> · <n> perguntas (<n> sem resposta) · Acervo: <n> documentos, <n> chunks
Configuração: <chunking> · <embedding> · <busca> · <reranker> · <modelo> · <prompt vN>

| Métrica | Anterior | Atual | Meta |
|---|---|---|---|
| recall@10 | | | |
| MRR | | | |
| Trechos enganosos no top k | | | |
| Contexto: liberou sem ter tudo / bloqueou tendo | | | |
| Fidelidade | | | |
| Recusa correta | | | |
| p95 / custo por pergunta | | | |

Mudança testada: <uma só> · Decisão: manter | reverter
Falhas analisadas: <id> — etapa que falhou — ação
Não verificado: <o que ficou de fora>
```

Com 50 perguntas, uma diferença de 1 ou 2 acertos pode ser ruído: olhe os casos que mudaram antes de declarar ganho.

## O que roda onde

| Onde | O quê |
|---|---|
| Todo build | Chunking, métricas, RRF, filtros, citação, regra do `ContextVerdict` (sem provedor) |
| Sob comando, com custo avisado | Avaliação com embedding e modelo reais (`@Tag("rag-eval")`, excluída do build padrão) |
| Produção | Amostra assíncrona, feedback do usuário, alerta de recusa ou custo fora do normal |
