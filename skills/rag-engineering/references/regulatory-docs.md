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
    PRIMARY KEY (source_document, source_path, target_document, target_path, relation)
);
```

Relações: `ALTERA`, `REVOGA`, `CITA`. Depois da busca, inclua os trechos citados pelos primeiros resultados (**um nível**, com limite e o mesmo filtro de escopo). A extração automática das referências **sugere**; revogação parcial é confirmada por pessoa antes de fechar a vigência.

## OpenAPI

- Uma operação por chunk: método, path, resumo, parâmetros, corpo, respostas e erros. Resolva os `$ref` até um nível legível e guarde `apiName`, `apiVersion`, `operationId`.
- Preencha `identifiers` com path, `operationId`, códigos de erro e nomes de campo.
- **Validar payload contra o schema é código**, com um validador de JSON Schema na versão certa da API. O LLM recebe o resultado da validação; não o calcula.

## Triagem apoiada por documentação

1. Extraia os dados do chamado (API, versão, operação, erro, data) com structured output e valide em Java. O chamado é texto de terceiros: dado, nunca instrução.
2. Sem data ou versão, o resultado é **inconclusivo** e lista o que pedir.
3. Rode as validações determinísticas.
4. Busque a regra vigente **na data do fato** e, em índice separado, casos encerrados parecidos. Precedente não prevalece sobre a norma.
5. Entregue evidência, validações, o que falta e, por último, a sugestão. A decisão é da pessoa.

Ordene a fila por prazo, origem e impacto, com regra fixa, nunca pela sugestão do modelo. Audite uma amostra em que o analista decide **sem ver** a sugestão, para medir o viés de só concordar.
