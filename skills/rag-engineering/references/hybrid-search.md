# Busca híbrida no PostgreSQL (pgvector + full-text + RRF)

Volte para a [skill](../SKILL.md). Assinaturas conferidas no Spring AI 2.1.1. Dependências, com versão pelo `spring-ai-bom`: `spring-ai-starter-vector-store-pgvector` e `spring-ai-rag`.

## Migration

`initialize-schema: false` (padrão): quem cria o schema é o Flyway. Troque `1536` pela dimensão do modelo escolhido.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE vector_store (
    id            UUID PRIMARY KEY,
    content       TEXT NOT NULL,
    metadata      JSONB NOT NULL,
    embedding     VECTOR(1536) NOT NULL,
    search_vector TSVECTOR GENERATED ALWAYS AS (
        setweight(to_tsvector('simple', coalesce(metadata ->> 'identifiers', '')), 'A')
        || to_tsvector('portuguese', content)
    ) STORED
);

CREATE INDEX idx_vector_store_embedding ON vector_store USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_vector_store_search ON vector_store USING gin (search_vector);
CREATE INDEX idx_vector_store_tenant ON vector_store ((metadata ->> 'tenantId'));
```

`identifiers` é um texto que a ingestão preenche com os códigos do chunk (código de erro, número da norma, nome do campo). A configuração `simple` não aplica stemming, então o código não é deformado. A coluna gerada não atrapalha o `PgVectorStore`, que grava só `id`, `content`, `metadata` e `embedding`.

## Escopo obrigatório

```java
package br.com.edimilsonldutra.data.dto;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Objects;

public record RagScope(String tenantId, LocalDate referenceDate) {

    public static final String CONTEXT_KEY = "rag_scope";

    public RagScope {
        Objects.requireNonNull(tenantId, "tenantId is required");
        Objects.requireNonNull(referenceDate, "referenceDate is required");
    }

    public int referenceDay() {
        return Integer.parseInt(referenceDate.format(DateTimeFormatter.BASIC_ISO_DATE));
    }
}
```

O service monta o `RagScope` com o usuário autenticado e a data validada, e o entrega pelo contexto do advisor: `.advisors(a -> a.param(RagScope.CONTEXT_KEY, scope))`. O modelo nunca escolhe esses valores.

## Busca textual

A pergunta em linguagem natural precisa de **OU** entre os termos: `plainto_tsquery` usa E e quase nunca casaria com uma frase inteira.

```java
package br.com.edimilsonldutra.repository;

import br.com.edimilsonldutra.data.dto.RagScope;
import org.springframework.ai.document.Document;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;
import tools.jackson.core.type.TypeReference;
import tools.jackson.databind.json.JsonMapper;

import java.util.List;
import java.util.Map;

@Repository
public class ChunkSearchRepository {

    private static final TypeReference<Map<String, Object>> METADATA_TYPE = new TypeReference<>() {};

    private static final String LEXICAL_SEARCH = """
            WITH q AS (
                SELECT replace(plainto_tsquery('portuguese', :text)::text, '&', '|')::tsquery
                    || replace(plainto_tsquery('simple', :text)::text, '&', '|')::tsquery AS query
            )
            SELECT v.id::text
            FROM vector_store v, q
            WHERE v.search_vector @@ q.query
              AND v.metadata ->> 'tenantId' = :tenantId
              AND (v.metadata ->> 'effectiveFrom')::int <= :referenceDay
              AND (v.metadata ->> 'effectiveTo')::int > :referenceDay
            ORDER BY ts_rank_cd(v.search_vector, q.query) DESC, v.id
            LIMIT :limit
            """;

    private static final String FIND_IN_SCOPE = """
            SELECT v.id::text AS id, v.content, v.metadata::text AS metadata
            FROM vector_store v
            WHERE v.id::text IN (:ids)
              AND v.metadata ->> 'tenantId' = :tenantId
              AND (v.metadata ->> 'effectiveFrom')::int <= :referenceDay
              AND (v.metadata ->> 'effectiveTo')::int > :referenceDay
            """;

    private final JdbcClient jdbcClient;

    private final JsonMapper jsonMapper;

    public ChunkSearchRepository(JdbcClient jdbcClient, JsonMapper jsonMapper) {
        this.jdbcClient = jdbcClient;
        this.jsonMapper = jsonMapper;
    }

    public List<String> searchIds(String text, RagScope scope, int limit) {
        return jdbcClient.sql(LEXICAL_SEARCH)
                .param("text", text)
                .param("tenantId", scope.tenantId())
                .param("referenceDay", scope.referenceDay())
                .param("limit", limit)
                .query(String.class)
                .list();
    }

    public List<Document> findByIds(List<String> ids, RagScope scope) {
        if (ids.isEmpty()) {
            return List.of();
        }
        return jdbcClient.sql(FIND_IN_SCOPE)
                .param("ids", ids)
                .param("tenantId", scope.tenantId())
                .param("referenceDay", scope.referenceDay())
                .query((rs, rowNum) -> new Document(
                        rs.getString("id"),
                        rs.getString("content"),
                        jsonMapper.readValue(rs.getString("metadata"), METADATA_TYPE)))
                .list();
    }
}
```

`findByIds` carrega os trechos que só a busca textual encontrou e **repete o filtro de escopo**: id na mão não é autorização.

## Fusão por posição (RRF)

O score do cosseno e o do `ts_rank_cd` não estão na mesma escala; o RRF usa só a posição em cada lista.

```java
package br.com.edimilsonldutra.services;

import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public final class ReciprocalRankFusion {

    private static final int RANK_CONSTANT = 60;

    private ReciprocalRankFusion() {
    }

    public static List<String> fuse(List<List<String>> rankings, int limit) {
        Map<String, Double> scores = new HashMap<>();
        for (List<String> ranking : rankings) {
            for (int position = 0; position < ranking.size(); position++) {
                scores.merge(ranking.get(position), 1.0 / (RANK_CONSTANT + position + 1), Double::sum);
            }
        }
        return scores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue(Comparator.reverseOrder())
                        .thenComparing(Map.Entry.comparingByKey()))
                .limit(limit)
                .map(Map.Entry::getKey)
                .toList();
    }
}
```

## Retriever

```java
package br.com.edimilsonldutra.services;

import br.com.edimilsonldutra.data.dto.RagScope;
import br.com.edimilsonldutra.repository.ChunkSearchRepository;
import org.springframework.ai.document.Document;
import org.springframework.ai.rag.Query;
import org.springframework.ai.rag.retrieval.search.DocumentRetriever;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.ai.vectorstore.filter.Filter;
import org.springframework.ai.vectorstore.filter.FilterExpressionBuilder;
import org.springframework.stereotype.Component;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Objects;

@Component
public class HybridDocumentRetriever implements DocumentRetriever {

    private static final int CANDIDATES = 40;

    private final VectorStore vectorStore;
    private final ChunkSearchRepository chunkSearchRepository;

    public HybridDocumentRetriever(VectorStore vectorStore, ChunkSearchRepository chunkSearchRepository) {
        this.vectorStore = vectorStore;
        this.chunkSearchRepository = chunkSearchRepository;
    }

    @Override
    public List<Document> retrieve(Query query) {
        if (!(query.context().get(RagScope.CONTEXT_KEY) instanceof RagScope scope)) {
            throw new IllegalStateException("RAG search without an access scope");
        }
        List<Document> semantic = vectorStore.similaritySearch(SearchRequest.builder()
                .query(query.text())
                .topK(CANDIDATES)
                .filterExpression(filterFor(scope))
                .build());
        List<String> semanticIds = semantic.stream().map(Document::getId).toList();
        List<String> lexicalIds = chunkSearchRepository.searchIds(query.text(), scope, CANDIDATES);

        Map<String, Document> byId = new HashMap<>();
        semantic.forEach(document -> byId.put(document.getId(), document));
        List<String> missing = lexicalIds.stream().filter(id -> !byId.containsKey(id)).toList();
        chunkSearchRepository.findByIds(missing, scope).forEach(document -> byId.put(document.getId(), document));

        return ReciprocalRankFusion.fuse(List.of(semanticIds, lexicalIds), CANDIDATES).stream()
                .map(byId::get)
                .filter(Objects::nonNull)
                .toList();
    }

    private static Filter.Expression filterFor(RagScope scope) {
        var filter = new FilterExpressionBuilder();
        return filter.and(
                filter.eq("tenantId", scope.tenantId()),
                filter.and(
                        filter.lte("effectiveFrom", scope.referenceDay()),
                        filter.gt("effectiveTo", scope.referenceDay()))).build();
    }
}
```

O `PgVectorStore` traduz o filtro para `jsonpath` e o embute no SQL. Por isso os valores vêm do servidor, e as datas são gravadas no metadata como **número**, não texto.

## Reranking

`DocumentPostProcessor` tem um método, `List<Document> process(Query query, List<Document> documents)`. Implemente-o sobre o reranker escolhido (multilíngue, se o acervo é em português), com timeout e **fallback para a ordem do RRF** quando ele falhar.

## Testes obrigatórios

Com Testcontainers (`pgvector/pgvector`) e `EmbeddingModel` falso de dimensão fixa:

1. Documento de outro tenant não aparece **nem** pela vetorial **nem** pela textual.
2. Duas versões do mesmo artigo: cada data traz só a sua; o dia exato da troca traz a nova.
3. Código exato (`ERRO-123`) é encontrado mesmo com embedding irrelevante.
4. Sem `RagScope` no contexto, a busca lança exceção.
5. Pergunta só com stopwords ou pontuação não gera erro de SQL.
6. Reprocessar o mesmo documento não muda a contagem de linhas.
7. Duas APIs com texto quase igual: com a API informada, só vem a dela **e** a norma geral, sem `apiName`, continua vindo (se o `RagScope` tiver esse filtro).
