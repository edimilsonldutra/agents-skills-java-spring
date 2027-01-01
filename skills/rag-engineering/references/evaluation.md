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
  "expectedAnswer": "Cinco dias úteis.",
  "answerable": true,
  "tags": ["prazo", "versao"],
  "validatedBy": "papel ou time"
}
```

Referencie o trecho por `documentId|version|path`, não pelo UUID do chunk: o conjunto precisa sobreviver a uma mudança de chunking. Separe cerca de 20% que **não** é usado para ajustar, só para confirmar no fim. Se o acervo tem casos históricos (chamados encerrados), os casos de teste ficam **fora do índice**.

## Métricas de busca

- **recall@k:** dos trechos esperados, quantos vieram entre os `k` primeiros. É a métrica principal: o que não foi recuperado não pode ser citado.
- **MRR:** média de `1 / posição` do primeiro trecho certo. Mostra o ganho do reranking.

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
        long found = retrieved.stream().limit(k).distinct().filter(expected::contains).count();
        return (double) found / expected.size();
    }

    public static double reciprocalRank(List<String> retrieved, Set<String> expected) {
        for (int position = 0; position < retrieved.size(); position++) {
            if (expected.contains(retrieved.get(position))) {
                return 1.0 / (position + 1);
            }
        }
        return 0.0;
    }
}
```

Perguntas sem resposta ficam fora do recall: nelas, meça a **recusa correta**. Relate as métricas **por tag** também; a média esconde que tabela ou versão vai mal.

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
| Todo build | Chunking, métricas, RRF, filtros, citação (sem provedor) |
| Sob comando, com custo avisado | Avaliação com embedding e modelo reais (`@Tag("rag-eval")`, excluída do build padrão) |
| Produção | Amostra assíncrona, feedback do usuário, alerta de recusa ou custo fora do normal |
