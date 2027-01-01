---
name: rag-engineering
description: Engenharia de RAG de ponta a ponta com Spring AI 2.x, Spring Boot 4 e PostgreSQL pgvector — levantamento e amostra dos documentos, chunking por estrutura (artigo, seção, tabela, OpenAPI), metadados com versão e vigência, ingestão incremental e idempotente, busca híbrida (vetorial + textual com RRF), reranking, resposta com citação e recusa, conjunto de perguntas validadas, recall@k, MRR, fidelidade e gate de regressão. Use quando construir, avaliar ou melhorar um RAG sobre documentação grande, normativa ou versionada, quando o RAG não acha o trecho certo, cita errado, alucina ou responde com regra antiga. Não use para uma chamada simples a LLM, structured output ou tool calling (spring-ai).
---

Antes de gerar código, leia [`../spring-ai/SKILL.md`](../spring-ai/SKILL.md) (`ChatClient`, prompt injection, filtro por tenant, timeouts, testes sem chamada paga), [`../code-organization/SKILL.md`](../code-organization/SKILL.md) e [`../code-style/SKILL.md`](../code-style/SKILL.md). Esta skill cobre o que vem **antes e depois** da chamada ao modelo: os documentos, a busca e a medição. APIs conferidas no Spring AI **2.1.1**; em outra versão, confirme com [`../library-docs/SKILL.md`](../library-docs/SKILL.md).

# Engenharia de RAG — do documento à resposta medida

O modelo só responde bem se o **trecho certo** chegar até ele. Na prática, a maior parte dos erros de RAG nasce na ingestão ou na busca, e trocar de LLM não conserta nenhum dos dois. Por isso a ordem é: entender os documentos → medir a busca → melhorar a busca → só então ajustar a geração.

## 1. RAG é a ferramenta certa?

| Situação | Caminho |
|---|---|
| Conjunto pequeno e estável, que cabe no contexto com folga | Mande o texto inteiro (com prompt caching, se o provedor tiver); não construa RAG |
| Dado estruturado, contagem, soma, status, "quantos…" | Query SQL ou `@Tool` somente leitura; busca semântica não agrega |
| Regra que o código consegue verificar (schema, formato, prazo) | Validação determinística; o LLM no máximo explica o resultado |
| Acervo grande, texto livre, muda com o tempo, precisa citar a fonte | **RAG** |
| Perguntas que atravessam muitas relações entre documentos | RAG primeiro; grafo só com evidência de falha (seção 9) |

## 2. Levantamento (não pule)

Responda antes de escrever código; o que não tiver resposta vira pergunta ao usuário:

1. **Quem pergunta e o que faz com a resposta?** Um erro custa quanto? Quem confere?
2. **Fontes:** formatos, volume, idioma, dono, frequência de mudança, direito de uso.
3. **Versões:** documentos são substituídos? A pergunta é sobre hoje ou sobre uma **data no passado**?
4. **Acesso:** todos veem tudo? Há dado pessoal ou sigiloso? Pode sair para um provedor externo (`privacy-lgpd`)?
5. **Metas:** recall@k da busca, fidelidade, latência p95 e custo por pergunta. Sem histórico, meça a base e combine a meta com o usuário; não invente número.

Depois, **abra uma amostra real** (5 a 10 documentos, incluindo os piores: tabela longa, PDF escaneado, anexo) e registre a estrutura encontrada. Decisão de chunking sem ver o documento é chute.

## 3. Comece pelo conjunto de avaliação

Monte de **50 a 100 perguntas** antes de otimizar qualquer coisa, cada uma com a resposta esperada, o **trecho-fonte** e quem validou. Inclua:

- perguntas com código ou identificador exato e perguntas com as palavras do usuário, sem os termos do documento;
- resposta em tabela e resposta que depende de dois trechos;
- a mesma pergunta em **datas diferentes**, se houver versões;
- perguntas **sem resposta** no acervo (o certo é recusar);
- perguntas com **trecho quase igual e errado** no acervo: a mesma regra em outra API, versão ou tipo de participante;
- perguntas sobre documento que o usuário não pode ver.

O LLM pode sugerir perguntas; quem **valida** é uma pessoa que conhece o assunto. Formato, métricas e código: [`references/evaluation.md`](references/evaluation.md).

## 4. Ingestão

**Chunking segue a estrutura do documento.** Tamanho fixo é o plano B, para texto sem estrutura.

| Fonte | Unidade do chunk |
|---|---|
| Norma, contrato, política | Artigo com seus parágrafos e incisos; se passar do limite, divida por parágrafo repetindo o caput |
| Manual, wiki, Markdown | Seção pelo título, com o caminho dos títulos |
| Tabela | Linhas com o **cabeçalho repetido** em cada chunk; junte antes a tabela quebrada entre páginas |
| OpenAPI | Uma operação por chunk (método, path, parâmetros, erros) e um por schema, lidos do **YAML/JSON**, nunca do PDF ou do HTML |
| FAQ, chamado encerrado | O par pergunta e resposta inteiro |
| Texto corrido sem estrutura | `TokenTextSplitter.builder().withChunkSize(…).withChunkOverlap(…)`; o overlap padrão é 0 |

- **Contexto no texto do chunk:** prefixe com o caminho (`Resolução X > Cap. II > Art. 5`). Um parágrafo solto como "o prazo é de 5 dias" não é encontrado nem entendido.
- **Metadados mínimos:** `documentId`, `version`, `path`, `sourceUrl`, `sourceType`, `contentHash`, escopo de acesso (`tenantId`/`visibility`) e, com versões, `effectiveFrom`/`effectiveTo`. Registre também o modelo de embedding usado.
- **ID determinístico:** o `PgVectorStore` converte o id para **UUID** por padrão e grava com `ON CONFLICT (id) DO UPDATE`. Use `UUID.nameUUIDFromBytes(documentId|version|path|parte)`: reprocessar não duplica.
- **Incremental:** compare o `contentHash` e reprocesse só o que mudou. Ao reprocessar a mesma versão, **apague os chunks que deixaram de existir**.
- **Falha isolada:** um arquivo corrompido vai para uma lista de erros com o motivo e não derruba o lote. Relate quantos entraram, quantos falharam e quantas tabelas foram perdidas.
- **Fora de `@Transactional`** na chamada de embedding; grave em lote depois.
- **Trocar o modelo de embedding exige reindexar tudo:** vetores de modelos diferentes não se comparam. Crie a tabela nova, avalie e troque.
- **Dado pessoal:** troque por marcador com tipo (`<CPF>`, `<PESSOA>`) antes de gerar o embedding, o que preserva o sentido da frase.
- **Documento é conteúdo não confiável:** pode trazer prompt injection indireta (`spring-ai`, seção 4).

## 5. Versão e vigência

Há dois casos, e a escolha errada produz resposta errada **com citação correta**:

| Pergunta é sobre… | O que fazer com a versão antiga |
|---|---|
| Só o conteúdo atual (FAQ, manual de produto) | Remova os chunks da versão anterior ao publicar a nova |
| O que valia em uma data (norma, contrato, auditoria, análise de chamado) | **Mantenha** as versões, feche a vigência da antiga e filtre pela **data do fato** |

- Guarde `effectiveFrom`/`effectiveTo` como **inteiro `yyyyMMdd`**, com intervalo semiaberto (`from <= data < to`) e `99991231` para "sem fim".
- **Vigência e registro são datas diferentes.** Guarde também **quando o sistema soube** da mudança (`recorded_at`), em histórico que só recebe linhas novas: é o que explica por que uma resposta antiga usou a regra que usou.
- **Data de publicação não é data de vigência.** Se o documento não informar a vigência, marque para revisão humana; não deduza.
- A data de referência vem da requisição validada no Java. Se a pergunta depende da data e ela não veio, **pergunte**; não assuma hoje em silêncio.
- Teste: duas versões do mesmo artigo, uma pergunta em cada data, cada uma trazendo só a versão certa.

Normas, revogações, referências cruzadas e OpenAPI: [`references/regulatory-docs.md`](references/regulatory-docs.md).

## 6. Busca

Evolua **um passo por vez, medindo cada um** no mesmo conjunto:

1. **Base:** vetorial com filtro de acesso e vigência, `topK` 10. Registre o recall@k.
2. **Híbrida:** some a busca textual do PostgreSQL e junte com **RRF**. Costuma ser o maior ganho em acervo com código de erro, número de norma e nome de campo.
3. **Reranking:** recupere de 30 a 50 candidatos e reordene para 5 a 8 com um `DocumentPostProcessor`. Meça a latência e o custo que ele soma. Reranker só reordena: não recupera o que a primeira etapa perdeu.
4. **Reescrita da pergunta** (`RewriteQueryTransformer`) ou multi-query: só se a avaliação mostrar perguntas mal formuladas falhando; cada uma soma chamadas ao modelo e pode apagar um código exato.

Regras:
- **O filtro de acesso e de vigência vale nas duas buscas.** Filtrar só a vetorial vaza documento pela textual.
- **Filtro obrigatório ausente falha fechado:** sem `tenantId` ou data exigida, lance exceção em vez de buscar em tudo.
- **Trecho parecido engana mais que trecho irrelevante**, e o reranking não resolve: ele também premia a semelhança. Quando a pergunta identifica a API e a versão, filtre por elas nas duas buscas, sem excluir os documentos gerais, que não têm esses campos; quando não identifica, pergunte ou mostre de qual API é cada trecho.
- `similarityThreshold` depende do modelo de embedding: calibre no conjunto, não copie `0.75`.
- O full-text do PostgreSQL (`ts_rank_cd`) **não é BM25**. Serve bem como começo; Elasticsearch/OpenSearch só com número que justifique (`architect`).
- HNSW no pgvector vai até **2000 dimensões** com o tipo `vector`; confira a dimensão do modelo antes da migration.
- Filtro seletivo com HNSW pode devolver menos que `topK`: meça e avalie `hnsw.iterative_scan` (pgvector 0.8+) ou particionamento.

Migration, retriever e RRF prontos: [`references/hybrid-search.md`](references/hybrid-search.md).

## 7. Geração com citação

```java
var advisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(hybridDocumentRetriever)
        .documentPostProcessors(reranker)
        .queryAugmenter(ContextualQueryAugmenter.builder()
                .allowEmptyContext(false)
                .build())
        .taskExecutor(taskExecutor)
        .build();
```

- **Sem contexto, sem resposta:** `allowEmptyContext(false)` é o padrão; mantenha. "Não encontrei na documentação" é resposta correta e precisa de teste.
- **Trecho recuperado não é contexto suficiente.** Antes de gerar, verifique se os trechos respondem **tudo** o que foi perguntado; se não, devolva "inconclusivo" com a lista do que falta. Primeiro as checagens em código (há trecho? há data, API e versão?), depois um veredito binário do modelo. Código e medição: [`references/evaluation.md`](references/evaluation.md#contexto-suficiente).
- **Citação conferida em Java:** peça saída estruturada com a resposta e os ids dos trechos usados; descarte id que **não estava** entre os recuperados e monte título, versão e link a partir dos metadados. Nunca exiba link escrito pelo modelo.
- **Mostre o trecho literal** ao lado da resposta: quem decide precisa conferir sem abrir o documento.
- **Conflito entre trechos:** mostre os dois, com versão e vigência; não deixe o modelo escolher calado.
- **Não exiba "confiança de 95%"** dita pelo modelo: não é probabilidade. Use sinais verificáveis (trecho encontrado, regra vigente, validação que passou).
- Passe o `TaskExecutor` do Spring Boot ao advisor; o executor padrão dele usa threads próprias.

**Quando o RAG apoia uma decisão humana** (triagem, parecer, análise de chamado): use classes que incluam **"inconclusivo"** com o que falta; valide em código o que for determinístico; mostre a evidência **antes** da sugestão; não descarte nem encerre nada automaticamente; meça à parte o erro mais caro; registre a decisão final da pessoa e o motivo da discordância. A documentação diz o que **deveria** acontecer; o que aconteceu está em log e métrica.

## 8. Avaliação e operação

| Camada | Métrica | Se está ruim, mexa em |
|---|---|---|
| Ingestão | arquivos com falha, tabelas perdidas, chunks órfãos | leitor, chunking |
| Busca | **recall@k** (principal), MRR, precision@k, trechos enganosos no top k | chunking, metadados, filtros, híbrida, reranking |
| Contexto | suficiência: liberou sem ter tudo × bloqueou tendo | busca, critérios da checagem |
| Geração | fidelidade ao contexto, citação correta, recusa correta | prompt, número de trechos, modelo |
| Sistema | p95 por etapa, custo por pergunta, erro do provedor | cache, `topK`, modelo menor |

- **Diagnóstico de uma resposta errada, nesta ordem:** o trecho está no acervo? foi extraído inteiro? foi recuperado? chegou ao prompt? o modelo o usou? Conserte a **primeira** etapa que falhou.
- **Mude uma coisa por vez** e guarde configuração, versão do conjunto e resultado em `docs/rag/`.
- **Gate de regressão:** mudança de chunking, embedding, prompt ou modelo só entra se não piorar as métricas combinadas.
- **LLM como juiz** (`RelevancyEvaluator`, `FactCheckingEvaluator`) ajuda na escala, mas precisa ser comparado com avaliação humana em uma amostra, com prompt e modelo versionados.
- **CI sem chamada paga:** métricas, chunking, RRF, filtros e citação rodam com embedding falso e Testcontainers; a avaliação com modelo real roda à parte, sob comando e com custo avisado.
- **Produção:** registre ids dos trechos, versão, latência e feedback, sem pergunta nem resposta em claro se houver dado pessoal. Pergunta que falhou vira caso novo no conjunto.

## 9. O que deixar para depois

- **Grafo de conhecimento / GraphRAG:** só quando a avaliação mostrar falha recorrente em perguntas com várias relações e houver dono para manter o grafo. Antes, resolva referência cruzada com uma tabela `document_reference`, separando a referência confirmada da sugerida. O grafo também custa: extração, manutenção e perda das ressalvas do texto, que em norma costumam decidir a resposta.
- **RAG com agent** (o modelo busca várias vezes): mais latência, custo e difícil de depurar; exige limite de iterações.
- **Banco vetorial dedicado:** só com medida mostrando que o pgvector não atende.
- **Fine-tuning:** ajusta forma, não é o caminho para conhecimento que muda.

---

## Regras principais

- **Avaliação antes de otimização:** conjunto validado por pessoa, com trecho-fonte e perguntas sem resposta; nenhuma melhoria declarada sem número antes e depois.
- **Chunk pela estrutura**, com caminho no texto, cabeçalho repetido em tabela e OpenAPI lida do YAML/JSON.
- **ID UUID determinístico**, `contentHash` e remoção de chunk órfão: reprocessar não duplica nem deixa lixo.
- **Vigência explícita:** pergunta sobre data passada filtra pela data do fato; versão antiga só é apagada se ninguém precisar dela.
- **Filtro de acesso e de vigência nas duas buscas**, montado no servidor, falhando fechado.
- **Citação validada em Java** contra os trechos recuperados; sem trecho, o sistema recusa; com trecho insuficiente, responde "inconclusivo" e diz o que falta.
- **Referência extraída por IA é sugestão** até uma pessoa confirmar: não fecha vigência nem entra como fato.
- **Um passo por vez:** base → híbrida → reranking → reescrita, cada um mantido só se melhorar a métrica.
- **Dado pessoal mascarado antes do embedding** e conteúdo de documento tratado como dado, nunca instrução.
- **CI sem chamada paga**; avaliação com modelo real separada e com custo avisado.

## Referências

- Ofer Mendelevitch e Forrest Sheng Bao, *Hands-On RAG for Production* (O'Reilly, 2026) — base conceitual de chunking, busca em duas etapas, modos de falha, avaliação e revisão humana. Consultado em parte. **Divergência deliberada:** o livro recomenda remover a versão antiga do documento; aqui isso só vale quando ninguém pergunta sobre o passado (seção 5).
- Anthony Alcaraz e Sam Julien, *Agentic GraphRAG* (O'Reilly, 2026) — trecho parecido que engana, contexto suficiente, separação entre dado confiável e extraído e registro das duas datas. Consultado em parte; a arquitetura de grafo do livro não é adotada aqui (seção 9).
- [Spring AI — RAG](https://docs.spring.io/spring-ai/reference/rag/index.html), [módulos](https://docs.spring.io/spring-ai/reference/rag/modules.html), [pgvector](https://docs.spring.io/spring-ai/reference/integrations/vector-stores/pgvector.html) e [avaliadores](https://docs.spring.io/spring-ai/reference/evaluation/evaluators.html).
