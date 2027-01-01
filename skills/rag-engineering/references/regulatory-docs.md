# Documentação normativa e técnica versionada

Volte para a [skill](../SKILL.md). Para acervos com norma, manual e especificação de API ao mesmo tempo, como a documentação de um ecossistema regulado.

## Inventário por fonte

| Fonte | Leitura | Vigência | Referência |
|---|---|---|---|
| Norma | Por artigo | Data de vigência no texto, não a de publicação | Altera, revoga, regulamenta |
| Manual e guia | Por seção | Por versão | Cita a norma |
| OpenAPI | Parser do YAML/JSON | Por versão da API e período de convivência | Schema e código de erro |
| FAQ e comunicado | Item inteiro | Data; pode ficar superado | Explica a norma |

Registre a **hierarquia entre as fontes** com quem conhece o assunto (a norma prevalece sobre a FAQ, por exemplo) e grave em `sourceType`. Não deduza a hierarquia nem a vigência: a dúvida vai para revisão humana.

## Divisão por artigo

```java
package br.com.edimilsonldutra.services;

import org.springframework.ai.document.Document;

import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.regex.Pattern;

public class ArticleSplitter {

    private static final Pattern ARTICLE_START = Pattern.compile("(?m)(?=^\\s*Art\\.\\s*\\d+)");
    private static final Pattern ARTICLE_NUMBER = Pattern.compile("^Art\\.\\s*(\\d+(?:\\.\\d{3})*(?:-[A-Z])?)");

    public List<Document> split(String title, String text, Map<String, Object> metadata) {
        List<Document> chunks = new ArrayList<>();
        String[] parts = ARTICLE_START.split(text);
        for (int index = 0; index < parts.length; index++) {
            String body = parts[index].strip();
            if (body.isEmpty()) {
                continue;
            }
            var matcher = ARTICLE_NUMBER.matcher(body);
            String path = matcher.find() ? "art-" + matcher.group(1) : "preambulo";
            Map<String, Object> chunkMetadata = new HashMap<>(metadata);
            chunkMetadata.put("path", path);
            chunks.add(new Document(chunkId(metadata, path, index), title + " > " + path + "\n" + body, chunkMetadata));
        }
        return chunks;
    }

    private static String chunkId(Map<String, Object> metadata, String path, int index) {
        String key = metadata.get("documentId") + "|" + metadata.get("version") + "|" + path + "|" + index;
        return UUID.nameUUIDFromBytes(key.getBytes(StandardCharsets.UTF_8)).toString();
    }
}
```

É um ponto de partida: confira na amostra real se há capítulo, anexo, artigo citado no início de linha ou texto riscado (redação revogada ainda visível). Artigo acima do limite do modelo de embedding precisa de uma segunda divisão por parágrafo.

## Revogação e referência cruzada

```sql
CREATE TABLE document_reference (
    source_document VARCHAR(120) NOT NULL,
    source_path     VARCHAR(200) NOT NULL,
    target_document VARCHAR(120) NOT NULL,
    target_path     VARCHAR(200) NOT NULL,
    relation        VARCHAR(20)  NOT NULL,
    origin          VARCHAR(20)  NOT NULL,
    status          VARCHAR(20)  NOT NULL DEFAULT 'SUGERIDA',
    reviewed_by     VARCHAR(120),
    recorded_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    PRIMARY KEY (source_document, source_path, target_document, target_path, relation),
    CHECK (relation IN ('ALTERA', 'REVOGA', 'CITA')),
    CHECK (origin IN ('FONTE', 'REGRA', 'LLM', 'PESSOA')),
    CHECK (status IN ('SUGERIDA', 'CONFIRMADA', 'REJEITADA')),
    CHECK (status = 'SUGERIDA' OR reviewed_by IS NOT NULL)
);

CREATE TABLE document_validity (
    document_id    VARCHAR(120) NOT NULL,
    version        VARCHAR(40)  NOT NULL,
    path           VARCHAR(200) NOT NULL,
    effective_from INTEGER      NOT NULL,
    effective_to   INTEGER      NOT NULL DEFAULT 99991231,
    recorded_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
    recorded_by    VARCHAR(120) NOT NULL,
    PRIMARY KEY (document_id, version, path, recorded_at),
    CHECK (effective_from < effective_to)
);
```

Depois da busca, inclua os trechos citados pelos primeiros resultados (**um nível**, com limite e o mesmo filtro de escopo).

**Sugerido não é confirmado.** `origin` diz de onde a referência veio (campo estruturado da fonte, regex, modelo ou pessoa) e `status`, se alguém conferiu:

- `REVOGA` e `ALTERA` só fecham vigência com status `CONFIRMADA`; revogação parcial vale para o artigo, não para o documento.
- `CITA` sugerida pode ampliar a busca; ao exibir, marque como não conferida.
- `REJEITADA` permanece na tabela, para a próxima extração não sugerir de novo. Reprocessar nunca sobrescreve a decisão de uma pessoa: use `ON CONFLICT DO NOTHING`.

**O que valia × o que o sistema sabia.** `document_validity` só recebe `INSERT`: correção de vigência é uma linha nova. Os metadados do chunk levam o valor mais recente, que a busca usa; o histórico responde à auditoria, como "por que a análise de 10/03 usou a regra antiga, se a nova já valia?".

```sql
SELECT known.version, known.effective_from, known.effective_to
FROM (
    SELECT DISTINCT ON (version) version, effective_from, effective_to
    FROM document_validity
    WHERE document_id = :documentId
      AND path = :path
      AND recorded_at <= :knownAt
    ORDER BY version, recorded_at DESC
) known
WHERE known.effective_from <= :referenceDay
  AND known.effective_to > :referenceDay;
```

Com `knownAt` na data da análise, mostra o que se sabia então; com `now()`, o que se sabe hoje. Grave o histórico e atualize os metadados na mesma transação. Duas linhas no resultado indicam versões sobrepostas: mande para revisão.

## OpenAPI

- Uma operação por chunk: método, path, resumo, parâmetros, corpo, respostas e erros. Resolva os `$ref` até um nível legível e guarde `apiName`, `apiVersion`, `operationId`.
- **APIs irmãs têm textos quase iguais.** Com a API e a versão conhecidas, acrescente as duas ao `RagScope` e filtre nas **duas** buscas. O filtro é "igual **ou ausente**": norma e manual geral não têm `apiName` e precisam continuar aparecendo.
- Preencha `identifiers` com path, `operationId`, códigos de erro e nomes de campo.
- **Validar payload contra o schema é código**, com um validador de JSON Schema na versão certa da API. O LLM recebe o resultado da validação; não o calcula.

## Triagem apoiada por documentação

1. Extraia os dados do chamado (API, versão, operação, erro, data) com structured output e valide em Java. O chamado é texto de terceiros: dado, nunca instrução.
2. Sem data ou versão, ou com [contexto insuficiente](evaluation.md#contexto-suficiente), o resultado é **inconclusivo** e lista o que pedir.
3. Rode as validações determinísticas.
4. Busque a regra vigente **na data do fato** e, em índice separado, casos encerrados parecidos. Precedente não prevalece sobre a norma.
5. Entregue evidência, validações, o que falta e, por último, a sugestão. A decisão é da pessoa.

Ordene a fila por prazo, origem e impacto, com regra fixa, nunca pela sugestão do modelo. Audite uma amostra em que o analista decide **sem ver** a sugestão, para medir o viés de só concordar.
