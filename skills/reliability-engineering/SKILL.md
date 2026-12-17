---
name: reliability-engineering
description: Site Reliability Engineering (livro SRE do Google): SLI/SLO e error budget como ponte entre confiabilidade e velocidade de mudança, os quatro sinais de ouro (latência, tráfego, erros, saturação), monitoramento acionável (alerta, ticket ou log — nunca e-mail ruidoso), toil e o teto de 50% de trabalho operacional, gestão de incidentes com playbook, postmortem sem culpa, change management e capacity planning. Use quando definir SLO/error budget, montar alertas e dashboards de produção, investigar uma queda, lentidão ou degradação, decidir se ainda cabe lançar mais uma mudança hoje, ou reduzir trabalho manual repetitivo com automação.
---

Antes de aplicar esta skill, leia também [`../observability/SKILL.md`](../observability/SKILL.md) (como instrumentar: Actuator, Micrometer, probes, logs), [`../resilience/SKILL.md`](../resilience/SKILL.md) (como o código se protege de falha), [`../release-management/SKILL.md`](../release-management/SKILL.md) (rollout, flags, go/no-go) e [`../technical-product-management/SKILL.md`](../technical-product-management/SKILL.md) (SLO como requisito de produto). Na AWS, veja [`../aws-observability/SKILL.md`](../aws-observability/SKILL.md) e, para escala, [`../kubernetes/SKILL.md`](../kubernetes/SKILL.md) e [`../jvm-performance/SKILL.md`](../jvm-performance/SKILL.md).

# SRE — Site Reliability Engineering

> "Hope is not a strategy." — ditado tradicional de SRE

Esta skill aplica o livro *Site Reliability Engineering* do Google (Beyer, Jones, Petoff & Murphy (eds.), O'Reilly, 2016) a um serviço Spring Boot, com base nos capítulos "Introduction", "Embracing Risk", "Service Level Objectives", "Eliminating Toil", "Monitoring Distributed Systems", "Release Engineering", "Simplicity", "Managing Incidents" e "Postmortem Culture". **"SRE is what happens when you ask a software engineer to design an operations team."** A diferença para o sysadmin tradicional: em vez de um time de ops separado que só reage a eventos — com dev querendo lançar e ops querendo estabilidade ("os dois times têm objetivos em tensão"), **SRE resolve essa tensão com engenharia**: o mesmo time mede o custo da confiabilidade (error budget) e usa esse número, não a política, para decidir o ritmo de mudança. SRE não compete com DevOps: **"pode-se ver o DevOps como uma generalização de vários princípios centrais de SRE para uma gama mais ampla de organizações"** — os dois convergem para automação no lugar de esforço manual e engenharia aplicada a operação.

## 1. SLI, SLO, SLA e error budget — a linguagem comum

**Definições (cap. 4, "Service Level Objectives"):**
- **SLI** (*Service Level Indicator*): "uma medida quantitativa cuidadosamente definida de algum aspecto do nível de serviço fornecido" — latência, taxa de erro, throughput; para serviço de leitura/escrita, **disponibilidade** é "a fração de requests bem formadas que tiveram sucesso" (não é binário no ar/fora do ar — é **proporção de eventos válidos**). **Todo sistema deveria se importar com corretude**, não só disponibilidade/latência.
- **SLO** (*Service Level Objective*): "um valor-alvo ou faixa de valores para um nível de serviço, medido por um SLI" (ex.: `SLI ≤ alvo`, ou `limite inferior ≤ SLI ≤ limite superior`).
- **SLA**: "um contrato explícito ou implícito com os usuários que inclui as consequências de atingir (ou não) os SLOs" — o teste é perguntar **"o que acontece se o SLO não for cumprido?"**: sem consequência explícita, **é um SLO, não um SLA** (o que a maioria chama de SLA, no dia a dia, é SLO).
- **Onde medir:** o ideal é **o mais perto do usuário possível** — latência do lado do cliente costuma ser mais relevante que latência medida só no backend (uma página pode responder rápido no servidor e ainda demorar para ficar usável no browser).
- **Como agregar:** prefira **distribuição e percentis** (p50/p99/p999) a média — **"uma média simples pode esconder caudas longas"**. Padronize o que cada SLI mede (intervalo de agregação, quais requests contam, como a latência é definida) para não reinventar o critério a cada vez.

**Como definir o alvo (cap. 4):** comece pelo que o **usuário** percebe (`technical-product-management`), não pelo que é fácil medir — "se você começar pelo que é fácil medir, vai acabar com SLOs menos úteis". Regras do livro: **não baseie o alvo na performance atual**; **mantenha simples**; **evite absolutos**; **tenha o mínimo de SLOs possível** (se você nunca ganha uma discussão de prioridade citando aquele SLO, ele provavelmente não vale a pena); **a perfeição pode esperar** — é melhor começar com um alvo frouxo e apertar depois do que começar rígido demais e ter que afrouxar. **SLO não é estático**: revise conforme aprende o comportamento real do sistema. E **não superentregue**: se a disponibilidade real fica muito acima do SLO declarado, o usuário passa a depender do nível **atual**, não do declarado — o alvo é teto **e** piso.

**100% é o alvo errado para quase tudo** (exceção: marca-passo, freio ABS). Custo e confiabilidade **não crescem linearmente** — "uma melhoria incremental de confiabilidade pode custar 100× mais que o incremento anterior" (mais máquina redundante, mais engenheiro construindo redução de risco em vez de feature). O caminho até o usuário já tem falhas antes do seu serviço (laptop, Wi-Fi, provedor, energia) — ele não distingue 99.99% de 100%, mas sente 99.9% × 99%.

**Error budget (cap. 3, "Embracing Risk"):**
- **Processo formal:** Produto/negócio define o SLO (quanta indisponibilidade o serviço pode ter por trimestre); o **monitoramento mede o real, como terceiro neutro**; a diferença entre o alvo e o real é o **orçamento de erro**. `Error budget = 1 − SLO`.
- **Exemplo do livro:** SLO de 99.999%/trimestre → orçamento de 0.001% de falha; um problema que causa 0.0002% de falhas **gastou 20% do orçamento do trimestre**.
- **Governança do ritmo:** orçamento disponível → lançamentos seguem livres, o time de produto **se autorregula**; orçamento **esgotado** → **trava lançamentos novos** (exceto o que corrigir o estouro) até o indicador normalizar, e o tempo vai para confiabilidade. Essa é a versão "liga/desliga" (mais simples); abordagens mais sutis desaceleram/revertem gradualmente perto do limite em vez de travar tudo de uma vez. **Funciona só se o time de confiabilidade tiver autoridade de fato para travar o lançamento.** Se os lançamentos travam demais, a opção é **afrouxar o SLO** (não ignorar o processo).
- **Uma falha deixa de ser "ruim"** e vira parte esperada da inovação — **"um orçamento de erro é só um SLO para cumprir os outros SLOs!"** — contanto que caiba no orçamento.
- **Disponibilidade agregada, não por tempo:** em serviço distribuído globalmente (sempre "no ar" em algum lugar), disponibilidade **por tempo de atividade** não é muito útil — meça por **taxa de sucesso das requests numa janela móvel** (ex.: diária): um serviço com 2.5M requests/dia e alvo de 99.99% pode errar até 250 requests naquele dia. Rastreie o orçamento **semanal ou diário**, não só no fechamento do trimestre.
- **Burn rate** (velocidade de consumo) importa mais que o SLI isolado: consumir 2% do orçamento mensal em 1 hora é emergência; consumir 2% em uma semana não é. Alertas em **múltiplas janelas** (ex.: 5 min **e** 1 h rápido demais = página agora; 6 h devagar = ticket) evitam alerta tardio e alerta por ruído de 1 minuto.

| SLI candidato | Métrica (Micrometer/Actuator) | SLO exemplo |
|---|---|---|
| Disponibilidade | `http.server.requests` com `status` fora de `5xx` / total (proporção de eventos válidos) | 99.9% em 30 dias |
| Latência | `http.server.requests` `sum`/`count` por rota, **em percentil** (p95/p99), sucesso e erro **separados** | p99 < 300 ms em 30 dias |
| Correção | taxa de resposta correta (ex.: checksum, teste sintético) — todo sistema deveria ter um SLI de correção | depende do domínio |
| Frescor (dados assíncronos) | lag do consumer (`messaging`) | lag p99 < 30 s |

## 2. Os quatro sinais de ouro (cap. 6, "Monitoring Distributed Systems")

**"Se você só pode medir quatro métricas do seu sistema voltado ao usuário, foque nestas quatro."**

| Sinal | O que é (definição do livro) | Onde olhar no Spring Boot |
|---|---|---|
| **Latência** | Tempo para atender a request — **separe a latência do sucesso da latência do erro**: um `500` por conexão de banco perdida pode responder *rápido*, e misturar isso na latência geral engana a conta. **"Um erro lento é ainda pior que um erro rápido"** — rastreie a latência do erro, não só filtre o erro fora | `http.server.requests` (Micrometer), percentis `p50`/`p95`/`p99` **por status**, nunca só a média |
| **Tráfego** | Quanta demanda está sendo colocada no sistema, numa métrica de alto nível específica do sistema (req/s HTTP, transações/s num key-value store) | `http.server.requests` contagem, throughput do consumer |
| **Erros** | Taxa de falha **explícita** (ex.: `5xx`), **implícita** (`200` com conteúdo errado) ou **por política** (ex.: "se o compromisso é responder em 1s, tudo acima disso é erro") | status HTTP, exceptions de negócio × técnicas (`exception-handling`), `resilience4j.circuitbreaker.state` |
| **Saturação** | O quão "cheio" o sistema está, no recurso mais restrito — **muitos sistemas degradam antes de 100% de utilização**, por isso ter um alvo de utilização é essencial. **A latência em alta é um indicador antecedente de saturação**: p99 numa janela pequena (1 min) já avisa cedo. Saturação também é **previsão** ("nesse ritmo, o disco enche em 4h") | pool de conexões, heap, fila do `@Async`, CPU/`run queue`, conexões do banco (`jvm-performance`) |

"Se você medir os quatro sinais de ouro e acordar um humano quando um deles estiver problemático (ou, no caso da saturação, **quase** problemático), seu serviço está, no mínimo, razoavelmente coberto." Para implementar a instrumentação em si (Actuator, Micrometer, tracing, probes), use `observability`/`aws-observability` — esta skill decide **o que** medir e **quando acordar alguém**, aquelas decidem **como** expor a métrica.

**Sintoma × causa (a distinção mais importante ao escrever monitoramento):** todo monitoramento responde duas perguntas — **o quê** está quebrado (sintoma) e **por quê** (causa, às vezes intermediária). Ex.: "estou servindo `500`/`404`" (sintoma) ← "os servidores de banco estão recusando conexão" (causa). **Prefira gastar esforço em capturar sintomas**; só se preocupe com causa quando ela for **bem definida e iminente** (ex.: "zero redundância" ou "quase cheio" contam como iminente).

## 3. Monitoramento acionável

**"Monitoring should never require a human to interpret any part of the alerting domain. Instead, software should do the interpreting, and humans should be notified only when they need to take action."** Toda saída de monitoramento cai em exatamente uma categoria:
- **Alerta** — ação humana **imediata**. Reserve para: burn rate rápido do error budget, golden signal fora do SLO, dependência crítica fora do ar.
- **Ticket** — ação necessária, **não imediata** (burn rate lento, degradação leve, capacidade se aproximando do limite em semanas).
- **Log** — ninguém precisa ler, a menos que outra coisa aponte para ali.

Um alerta que ninguém age vira ruído, e ruído ensina o time a **ignorar o pager** (fadiga de alerta) — o pior resultado possível. **"Alertas por e-mail têm valor muito limitado e tendem a ficar dominados por ruído"** — evite-os para qualquer coisa que precise de ação. **Alerte no sintoma do usuário (SLO), não na causa interna**: "p99 de latência violando o SLO" dispara ação; "CPU em 85%" é informação, não necessariamente um problema (pode ser normal sob carga). Prefira alertas **baseados em SLO/burn rate** a limiares fixos arbitrários (`resilience` já lista o que alertar no circuit breaker/bulkhead — reaproveite).

**Cinco perguntas antes de criar (ou manter) um alerta** (cap. 6): essa condição é um problema real, urgente e com ação possível? Alguém algum dia **ignoraria** esse alerta — e por quê? Os usuários estão **de fato e negativamente** afetados? A ação é **possível, urgente e não automatizável**? Já existe outro alerta cobrindo isso? Se a resposta cair em "não" em qualquer uma, o alerta provavelmente não deveria existir (ou deveria virar ticket/log). **Toda página deveria exigir inteligência** — nada que um script já resolveria sozinho.

**Simplicidade contra fragilidade:** regras de alerta devem ser **simples de entender e representar uma falha clara** — "tão simples quanto possível, nunca mais simples". Evite sistemas "mágicos" que tentam aprender limiar ou detectar causalidade automaticamente, e hierarquias de dependência complexas — Google teve "sucesso limitado" com elas. Um pipeline de alerta saudável **foca em sintomas para acordar gente**, reservando heurísticas por causa como apoio de debug.

## 4. Toil — o trabalho que não deveria existir (cap. 5, "Eliminating Toil")

**"Se um operador humano precisa tocar seu sistema durante a operação normal, você tem um bug."** (Carla Geisser, epígrafe do capítulo — e **"o normal muda conforme o sistema cresce"**.)

**Toil** não é só "trabalho que eu não gosto de fazer" — é trabalho **ligado a rodar um serviço em produção** que bate com um ou mais destes seis traços (quanto mais traços, mais é toil):
| Traço | O que significa |
|---|---|
| **Manual** | O tempo de **mão na massa** conta como toil mesmo que um script faça o trabalho pesado — rodar o script à mão ainda é manual |
| **Repetitivo** | A **primeira ou segunda vez** que você faz algo não é toil (é trabalho novo); toil é o que se repete |
| **Automatizável** | Se uma máquina faz tão bem quanto um humano, ou a necessidade da tarefa pode ser **desenhada para fora**, é toil. Se julgamento humano é essencial, provavelmente não é — **mas cuidado:** um alerta mal desenhado que *força* julgamento humano continua sendo toil até o sistema ser redesenhado, não um traço "intrínseco" da tarefa |
| **Tático** | Guiado por interrupção e reativo, não por estratégia — **"atender alerta do pager é toil"** |
| **Sem valor duradouro** | Se o serviço fica no **mesmo estado** depois da tarefa, era toil; uma tarefa que deixa melhoria permanente não é, mesmo com trabalho braçal envolvido |
| **Cresce O(n) com o serviço** | Se o esforço escala **linearmente** com tamanho do serviço/tráfego/usuários, é toil — um serviço bem desenhado cresce **uma ordem de grandeza sem trabalho adicional** |

**O que NÃO é toil:** *overhead* (reunião, OKR, RH — não está ligado a rodar o serviço) e trabalho "grosseiro mas valioso" (ex.: limpar toda a configuração de alerta pode ser chato, mas tem **valor duradouro** — não é toil). Engenharia de software e de sistemas (escrever automação, desenhar monitoramento) também não é toil: produz **melhoria permanente**.

**O teto não é "nunca mais que 50% num dia"**: é uma **meta média por SRE, ao longo de trimestres/ano** (toil é irregular). **"Sem engenharia constante, a carga operacional cresce e pode rapidamente tomar 100% do tempo de todo mundo."** Na prática do próprio Google, a média medida fica em **~33%** (com outliers de 0% a 80%) — o **50% é teto**, não meta a bater. Se uma pessoa reporta toil em excesso, o ajuste é **redistribuir a carga** no time; se o time inteiro fica **abaixo de 50% em engenharia** por muito tempo, é sinal de que algo está errado — não é motivo de orgulho.

**Por que isso importa além de "é chato":** o livro lista as consequências do toil sem controle — **estagnação de carreira, baixo moral, confusão, atraso de progresso, cria precedente** (vira expectativa permanente), **promove rotatividade**, **quebra a confiança** (o compromisso de 50% engenharia é uma promessa feita a quem entra no time).

Exemplos de automação (ligados às skills do pacote): autoscaling por fila/CPU em vez de pedido manual (`kubernetes` — HPA/KEDA), rollback automático por canário (`release-management`, `argocd`), *runbook* como script/Job em vez de passo a passo manual, rotação de segredo pelo Secrets Manager em vez de troca manual (`aws-rds-secrets-manager`), *self-healing* por readiness/liveness corretos (`observability`) em vez de reinício manual. **Meta:** sistemas **automáticos, não apenas automatizados** — o sistema reage sozinho; automação é só o script que alguém ainda precisa disparar.

## 5. Gestão de incidentes (Incident Command System)

O livro adapta para operação de software o **Incident Command System** usado em resposta a desastres (FEMA). Três falhas clássicas sem esse processo: **foco técnico estreito** (ninguém de fora enxerga o quadro todo), **comunicação ruim** (stakeholders no escuro) e **freelancing** (alguém aplica uma correção não combinada, por conta própria, e piora tudo).

- **Quando declarar um incidente** (basta **um** "sim"): precisa envolver um **segundo time** para corrigir? A falha é **visível para o cliente**? Segue **sem solução depois de ~1 hora** de análise concentrada? **"É melhor declarar cedo e fechar como incidente simples do que montar o processo horas depois de um problema que já cresceu."**
- **Separação recursiva de responsabilidades** — cada papel conhece seu limite e não pisa no do outro; isso dá **autonomia** (ninguém precisa "checar com todo mundo" antes de agir dentro do próprio papel). Papel sobrecarregado **delega** (ou abre um subincidente), em vez de acumular tudo:
  | Papel | Dono de | Regra-chave |
  |---|---|---|
  | **Incident Command (IC)** | Estado geral, estrutura a força-tarefa, atribui responsabilidade por prioridade, remove obstáculo do Ops | Por padrão **acumula todo papel que ainda não delegou** |
  | **Ops** | Aplica a mitigação técnica | **"O time de Ops é o único que deve alterar o sistema durante o incidente"** — ninguém mais aplica fix por conta própria |
  | **Comunicação** | Rosto público do incidente; atualização periódica a stakeholders (sem afogá-los em detalhe técnico) | Mantém o **documento vivo** correto, se o IC não o fizer |
  | **Planejamento** | O que sobra de operacional de longo prazo: abrir bugs, handoffs, rastrear o que divergiu do normal (para reverter depois) | Libera o Ops para focar só na mitigação |

  Em time pequeno, **uma pessoa acumula papéis** — mas **mantenha a separação de pensamento**: quem mitiga não é obrigado a também estar explicando o status a todo mundo ao mesmo tempo.
- **Documento vivo do incidente** é **"a responsabilidade mais importante do IC"**: um único lugar, de preferência **editável simultaneamente**, atualizado em tempo real — pode ficar "bagunçado, mas tem que ser funcional". Timestamps, o que foi observado, o que foi tentado; vira o esqueleto do postmortem (escrever de memória depois perde detalhe e introduz viés). Guarde-o para a análise do postmortem.
- **Handoff explícito** (troca de plantão, troca de fuso): o IC que sai **briefa** o que entra, atualiza o documento, e só se desliga depois de ouvir a confirmação clara — **"Agora você é o incident commander, certo?"** — e **avisa o resto do time** quem está no comando agora. Sem essa confirmação, ninguém sabe quem decide.
- **Severidade** declarada desde o início (ex.: SEV1 = SLO violado e sem mitigação conhecida; SEV2 = degradado mas mitigado; SEV3 = risco sem impacto ainda) muda o ritmo de comunicação, não só a prioridade técnica.
- **Mitigar primeiro, diagnosticar depois** ("Humans add latency"): a causa raiz não acelera porque você está sob pressão — pare a sangria (rollback, feature flag off, escalar réplica, abrir o circuit breaker manualmente), **depois** investigue.
- **Prática reduz o processo a reflexo**: a competência de gestão de incidente **atrofia rápido sem uso constante** — reaproveite o mesmo framework em mudanças de rotina que cruzam times/fusos, inclua-o em teste de disaster-recovery, e faça **role-play** de um incidente já resolvido para treinar os papéis. Alterne quem é IC a cada incidente — todo mundo deve conhecer todos os papéis.

**Checklist do livro ("Best Practices for Incident Management"):** **Priorize** (estancar, restaurar, preservar evidência para a causa raiz) → **Prepare** (documente o processo antes, com quem vai usá-lo) → **Confie** (autonomia plena dentro do papel de cada um) → **Introspecte** (sinta pânico/sobrecarga? peça mais apoio) → **Considere alternativas** (reavalie periodicamente se o caminho ainda faz sentido) → **Pratique** (até virar automático) → **Alterne os papéis** (não seja sempre o mesmo IC).

## 6. Postmortem sem culpa (cap. 15, "Postmortem Culture: Learning from Failure")

**Quando escrever (defina os gatilhos antes do incidente, não durante):** indisponibilidade ou degradação visível ao usuário acima de um limiar; **perda de dado, de qualquer tamanho**; intervenção do on-call (rollback, redirecionamento de tráfego); tempo de resolução acima de um limiar; **falha do próprio monitoramento** (geralmente significa que o incidente foi descoberto manualmente). Além desses gatilhos objetivos, **qualquer stakeholder pode pedir um postmortem**. Escreva também para **todo incidente relevante que não acordou ninguém** — esses "são ainda mais valiosos": revelam um buraco no monitoramento antes que ele doa de verdade.

**Cultura sem culpa:** um postmortem é sem culpa quando **"foca em identificar as causas contribuintes do incidente sem indiciar nenhum indivíduo ou time por comportamento ruim ou inadequado"** e **"assume que todos os envolvidos tiveram boa intenção e fizeram o certo com a informação que tinham"** (prática que vem de saúde e aviação, onde todo "erro" é oportunidade de fortalecer o sistema). **"Você não consegue 'consertar' pessoas, mas consegue consertar sistemas e processos."** Cultura de apontar o dedo faz as pessoas **esconderem informação por medo de punição** — e estigmatizar quem escreve postmortem com frequência varre problema para debaixo do tapete. Sem culpa **não é sinônimo de leniente**: reformule a reclamação ("fulano quebrou X de novo") como item de melhoria acionável ("o backend frágil Y precisa de Z para parar de acordar o time toda semana").

**Causa raiz com os Cinco Porquês:** não pare no primeiro sintoma — pergunte **"por quê"** repetidamente (tipicamente 5 vezes, às vezes menos, às vezes mais) até chegar numa causa **sistêmica e acionável**, nunca em "a pessoa errou" (isso é sintoma de processo falho, não a causa raiz — e normalmente há mais de uma cadeia de causas contribuindo, não só uma).
```
1. Por que a API ficou fora do SLO por 40 min? → O pool de conexões do banco esgotou.
2. Por que o pool esgotou? → Uma query sem índice travou conexões por minutos sob o deploy novo.
3. Por que a query sem índice foi para produção? → O teste de carga não cobre o volume real da tabela loans.
4. Por que o teste de carga não cobre isso? → Ninguém atualiza a massa de teste desde que a tabela cresceu 50×.
5. Por que ninguém atualiza? → Não existe dono nem gatilho (ex.: alerta de crescimento de tabela) para essa manutenção — **toil invisível, sem automação**.
```
A ação de acompanhamento nasce do **último porquê acionável** (aqui: automatizar a atualização da massa de teste de carga, não só "revisar a query"), e cada cadeia de causa pode ter sua própria ação — **a causa raiz raramente é uma linha só**.

```markdown
# Postmortem: <título curto, sem culpar pessoa>
Severidade: SEV1|SEV2|SEV3 · Duração: <início–fim> · Impacto: <usuários/SLO afetado, orçamento consumido>

## Linha do tempo
<timestamp> — <evento observado ou ação tomada>

## Causa raiz
<a cadeia de causas — "o quê" e "por quê", nunca "quem">

## O que funcionou / o que não funcionou
## Ações de acompanhamento
| Ação | Dono | Prazo | Previne |
|---|---|---|---|
```

Grave em `docs/incidents/<data>-<slug>.md` (confirme com o usuário antes de gravar, como qualquer documento novo). Ações de acompanhamento **sem dono e prazo não acontecem** — e viram toil disfarçado de boa intenção. **Nunca cole dado pessoal real** (e-mail, CPF, payload de usuário) na linha do tempo ou nos logs citados — mascare ou referencie o `id` interno (`privacy-lgpd`).

**"Nenhum postmortem fica sem revisão":** **"um postmortem não revisado é como se nunca tivesse existido."** Antes de considerar fechado, confira: os dados do incidente foram coletados? A avaliação de impacto está completa? A causa raiz foi fundo o suficiente (5 Porquês)? O plano de ação é adequado e tem prioridade certa? O resultado foi compartilhado com quem precisa saber? Depois de revisado, ele entra no **repositório de incidentes passados** do time — compartilhado abertamente, nunca só na cabeça de quem respondeu. E **recompense visivelmente** quem agiu rápido e transparente (reverter cedo, escrever o postmortem sem rodeio) — o que se celebra é lidar bem com a falha, não escondê-la.

## 7. Change management e release engineering (cap. 8, "Release Engineering")

- **~70% das interrupções vêm de uma mudança** em um sistema que já funcionava — não de hardware ou de idade do código (cap. 1). Automatize **rollout progressivo, detecção rápida e rollback seguro** em vez de confiar em disciplina humana.
- **Quatro princípios de release engineering:** **self-service** (o time dono decide quando lançar; a release é automática, só chama um humano se algo der errado — o paralelo aqui é o pipeline de CI/CD do próprio time, não um "release engineer" central); **alta velocidade** (lançamentos frequentes = menos mudança por lançamento, mais fácil de isolar o que quebrou); **builds herméticos** (reprodutíveis, independentes do que está instalado na máquina que buildou — sem "floco de neve único"; `maven-config`/`github-actions`); **aplicação de política** (revisão de código obrigatória para quase toda mudança).
- **Canário ajustado ao risco do serviço:** comece pequeno (alguns jobs) e expanda — **"o objetivo é ajustar o processo de deploy ao perfil de risco do serviço"**: expansão exponencial rápida para serviço grande e tolerante, rollout estendido por dias para infraestrutura sensível (`release-management`, `argocd`/`kubernetes`: rolling update, `kubectl rollout undo`).
- **Configuração separada do binário** sempre que possível — um flag ruim corrigido **sem precisar rebuildar e republicar o binário inteiro** é mais rápido e mais seguro de reverter (`aws-parameter-store`, ConfigMap).
- **"Mudança de configuração é fonte potencial de instabilidade"** tanto quanto mudança de código — trate os dois com o mesmo rigor de revisão e rollout.

## 8. Capacity planning

- Preveja crescimento **orgânico** (uso normal) e **inorgânico** (campanha, lançamento, viralização), e **teste a carga de verdade** antes de precisar dela (`jvm-performance`) — capacidade é cara, então provisione rápido mas com disciplina, nunca "porque sim".
- **Eficiência e performance:** perda de performance é perda de capacidade — o mesmo tráfego custa mais hardware se o código for ineficiente (`jvm-performance`, pool × conexões do banco).

## 9. Simplicidade (cap. 9, "Simplicity")

**"O preço da confiabilidade é a busca pela mais extrema simplicidade"** (Hoare). **"Simplicidade de software é pré-requisito para confiabilidade"** — todo sistema é instável por natureza; só fica perfeitamente estável "se existir num vácuo". Mudança de código, biblioteca ou base de usuários é o que introduz instabilidade — e **"toda nova linha de código é um passivo"** num serviço sempre-ligado.

- **"Chato" é uma virtude**: não queremos programa "espontâneo e interessante" — queremos que ele **siga o script**. Distinga complexidade **essencial** (inerente ao problema) de **acidental** (desnecessária, que o time introduziu).
- **API mínima:** "a perfeição é atingida não quando não há mais nada a acrescentar, mas quando não há mais nada a tirar" (Saint-Exupéry) — menos método, menos parâmetro, mais fácil de entender; uma API pequena costuma ser sinal de um problema **bem compreendido**.
- **Delete código morto** em vez de comentar ou esconder atrás de flag permanentemente desligada — o caso Knight Capital é o exemplo clássico de "bomba-relógio" guardada atrás de flag.
- **Acoplamento fraco** entre binário e configuração (deploy independente), versionamento de API para o consumidor migrar sem reconstrução completa.
- **Lançamentos pequenos e incrementais** em vez de grandes lotes — como *gradient descent*: cada passo pequeno é avaliado isoladamente (`release-management`).
- **SRE's job, resumido pelo livro:** "manter agilidade e estabilidade em equilíbrio" — processos confiáveis de rollout, na prática, **aumentam** a agilidade do time de dev (mudança mais fácil de ver e debugar), em vez de brecá-la.

Prefira a solução mais simples que atende o SLO (`architect` e as skills de arquitetura) — **confiabilidade é, em parte, consequência de design**, não só de monitoramento.

## 10. "24/7" com este agent — o que é real e o que precisa de agendador

Um agent do Claude Code roda **quando é invocado**; ele não é, por si só, um daemon residente. "Monitorar 24/7" de verdade exige duas peças:
1. **O que detecta a tempo real** continua sendo a infraestrutura de observabilidade (Prometheus Alertmanager, CloudWatch Alarms, PagerDuty…) instrumentada via `observability`/`aws-observability` — ela nunca dorme e não depende deste agent estar rodando.
2. **Este agent entra em dois momentos**: (a) **sob alerta/incidente** — alguém (ou a automação de on-call) invoca o `sre` para triagem rápida, diagnóstico e postmortem; (b) **em verificação recorrente** — agendado (skill `loop`, `CronCreate`, um `CronJob` do Kubernetes ou um workflow agendado do GitHub Actions) para rodar uma checagem periódica (status dos SLOs, burn rate do error budget, alertas abertos, deploys recentes) e **abrir o que achar** (ticket, ajuste de SLO, ou — em caso de burn rate rápido — pedir confirmação para travar lançamentos). Nunca afirme que está "rodando 24/7" sem esse agendador externo por trás; diga explicitamente qual dos dois modos está em uso.

## Regras principais

- **SLI/SLO/SLA têm definição formal** (cap. 4): SLI é a medida, SLO é o alvo, SLA é o SLO **com consequência contratual** — se não há consequência explícita, é SLO, não SLA. **SLO é decisão de produto**, não "o que o sistema aguenta": comece pelo que o usuário percebe, poucos SLOs, não baseie no desempenho atual, não supere entregue.
- **Error budget = 1 − SLO** (cap. 3), medido pelo monitoramento como **terceiro neutro**; governa o ritmo de lançamento (orçamento disponível = lança livre; estourado = trava, exceto o fix) — combinado **antes** do incidente. Em serviço distribuído, meça **disponibilidade agregada** (taxa de sucesso numa janela móvel), não tempo de atividade.
- **Os quatro sinais de ouro** (cap. 6: latência, tráfego, erros, saturação) cobrem a maior parte do que vale alertar; **separe latência de sucesso da de erro** ("um erro lento é pior que um erro rápido"); saturação alerta **antes** de 100% de utilização.
- **Sintoma, não causa**, na maioria dos alertas; **alerta, ticket ou log — nunca misturados** num e-mail ruidoso; as **cinco perguntas** antes de criar um alerta; regra simples e clara bate limiar "mágico" aprendido automaticamente.
- **Toil tem seis traços** (manual, repetitivo, automatizável, tático, sem valor duradouro, cresce O(n)) e **teto de ~50% em média por trimestre/ano** (não por dia) — meça, e automatize o que ultrapassar; sistemas automáticos, não só automatizados.
- **Declare incidente cedo** (2º time, visível ao cliente, ou sem solução em ~1h); **separe papéis** (IC, Ops — só ele altera o sistema —, Comunicação, Planejamento); **documento vivo** desde o início; **handoff só com confirmação explícita**; **mitigue primeiro, diagnostique depois**; playbook escrito reduz MTTR em ~3×.
- **Postmortem é obrigatório** sob gatilhos definidos **antes** do incidente (impacto visível, perda de dado, intervenção do on-call, resolução lenta, falha de monitoramento); **sem culpa** (corrige sistema, não pessoa); **causa raiz pelos Cinco Porquês**; **nenhum postmortem sem revisão**; ação sem dono e prazo é toil disfarçado.
- **~70% das interrupções vêm de mudança**: rollout progressivo ajustado ao risco do serviço, config separada do binário, e rollback automático batem disciplina manual.
- **Simplicidade é pré-requisito de confiabilidade**: toda linha nova é passivo; prefira "chato" e API mínima a "interessante".
- **"24/7" real = observabilidade que nunca dorme + este agent sob demanda ou agendado** — nunca afirme o contrário sem o agendador por trás.
