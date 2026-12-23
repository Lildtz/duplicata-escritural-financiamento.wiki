# Arquitetura

O monorepo produz três executáveis Spring Boot. A **API do Banco DUP** (`duplicata-escritural-financiamento-api`) solicita autorização, consulta Duplicatas e executa suas análises. A **Signatária simulada** mantém a Escrituração e o Registro simulado. Sua **API** (`duplicata-escritural-signataria-api`) atende aos contratos externos e seu **Worker** (`duplicata-escritural-signataria-worker`) executa os agendadores dos processamentos duráveis. Os dois executáveis da Signatária dependem da biblioteca interna `duplicata-escritural-signataria-processamento` e usam o mesmo schema PostgreSQL, versionado com Flyway.

O Banco DUP usa `GatewayRegistradora` e `GatewayRegistradoraHttp` para consumir o REST legado autorizado. Cada instituição controla seus modelos e dados. O acesso a Duplicatas, a vigência do Opt-in e a materialização da Agenda são decididos pela Signatária. Roteamento, descoberta de participantes e interoperabilidade ficam fora da responsabilidade do Banco DUP. [Integração HTTP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md) · [Escrituração durável](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md) · [Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md)

A Signatária expõe o resumo da Carteira e a busca de Duplicata por IUD no perfil local. As duas rotas compõem os dados nominais e financeiros da mesma fotografia sob o lock do Opt-in original. A V10 distingue fotografias legadas e preserva insuficiência ou contradição por medida. [Consultas de Carteira](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#consultas-de-carteira)

A triagem por IUD é um caso de uso interno do Banco DUP no perfil `local`. Ela usa `ServicoJornadaRde` para ler a fotografia autorizada e compartilha o motor de elegibilidade com o legado. O Banco DUP avalia o valor nominal e o vencimento na data comercial da fotografia. A Signatária decide o acesso a cada leitura protegida pelo Opt-in original. [Componentes do Banco DUP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#banco-dup) · [Triagem por IUD](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md#triagem-por-iud-na-agenda-online)

A seleção nominal por IUDs é interna ao Banco DUP no perfil `local`. `ServicoSelecaoNominalRde` usa a consulta em lote de `ServicoJornadaRde`, o motor de elegibilidade da 5.1 e o cálculo de concentração compartilhado com a análise histórica. A seleção mantém os IUDs da fotografia autorizada. A análise histórica usa os UUIDs e a validação da posição. A Signatária mantém a decisão de acesso por leitura. [Componentes do Banco DUP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#banco-dup) · [Seleção nominal](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md#seleção-nominal-de-múltiplos-iuds)

O Banco DUP reutiliza a seleção nominal e as evidências de uma única leitura em lote pelo `GatewayRde`. O motor Java calcula o desconto comercial simples, com taxa mensal prefixada e dias corridos divididos por 30. A composição avalia o IOF-Crédito por operação dentro do recorte fiscal e usa a tarifa informada para estimar o líquido. A Signatária revalida o Opt-in a cada leitura protegida. [Componentes do Banco DUP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#banco-dup) · [ADR 0012](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0012-simulacao-de-desconto-de-duplicatas.md)

A Signatária usa Spring Data JPA nas operações convencionais do Opt-in. A Agenda adquire o lock compartilhado por JPA, e o Opt-out usa `FOR UPDATE` nativo para manter a exclusão contra `FOR KEY SHARE`. A escrita do Opt-in e a conclusão do comando via JDBC compartilham uma transação. [Autorização e concorrência](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#autorização-e-concorrência)

Na materialização da Agenda, a Escrituração usa `JdbcClient` para projetar em uma instrução PostgreSQL somente os fatos necessários do JSONB. A leitura ocorre na transação que mantém o lock do Opt-in original. [Guia da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#fronteiras-e-identidades)

As filas de Opt-in e Agenda usam JDBC para receber comandos, reservar trabalho e confirmar transições condicionais. Na Agenda, a inserção em lote e a conclusão da fotografia confirmam na mesma transação sob o Opt-in original. [Comandos de Opt-in](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md#processamento-interno-dos-comandos) · [Processamento da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#processamento-assíncrono)

O diagrama do README mostra os papéis do Sacador e do Financiador nas jornadas legada e RDE. O guia de observabilidade reúne logs, métricas, tracing e diagnóstico local. [Diagrama das jornadas](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#negócio-e-produto) · [Observabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/observabilidade.md)

O Banco DUP também dispõe da porta interna `GatewayRde` para operar com o subconjunto local. A 5.4.8 acrescenta um serviço interno para correlacionar recibos e compor a fotografia por leituras limitadas. [Jornada RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#jornada-do-financiador) Kafka fica restrito à instituição que o operar. [Adapter RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md) Bancos, clusters, tópicos, Outbox, Inbox e modelos de domínio pertencem à sua instituição. O piloto original usava Kafka e Outbox em uma única JVM. A decisão complementar do ADR 0007 separa admissão e processamento em executáveis da mesma instituição. Interoperabilidade depende de caso de uso e aprovação. [Roadmap versionado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md)

A Signatária usa `clock_timestamp()` do próprio PostgreSQL para reservas, retentativas, vigência e autorização na Escrituração, Outbox, Opt-in, Opt-out, Agenda e autorização legada. O corte de Escrituração e Outbox é conjunto. O relógio civil do primário opera sem garantia de monotonicidade. Ajustes de hora e trocas de primário podem adiantar ou fazer regredir o tempo. O fencing protege contra tentativas substituídas. O ensaio de separação troca executáveis sobre o mesmo primário. Após uma troca de primário, confira a sincronização e o marco temporal antes da retomada. Diante de regressão ou desvio relevante, suspenda as decisões afetadas e reconcilie os efeitos. [ADR 0010](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0010-autoridade-temporal-distribuida-da-signataria.md) · [Corte e rollback](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md#corte-e-rollback-da-autoridade-temporal) · [Sincronização e regressão do primário](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md#sincronização-e-regressão-do-relógio-do-primário)

Com o ADR 0007 integrado à `main` no PR #37, API e Worker da Signatária têm bootJARs e imagens próprios e dependem da biblioteca interna `duplicata-escritural-signataria-processamento`. A API atende a fronteira HTTP e grava a Outbox na transação de admissão quando o piloto Kafka está habilitado. O Worker executa os agendadores, o relay e o consumidor Kafka. Ambos validam o mesmo schema PostgreSQL e dependem de uma migration pontual com credencial própria. [ADR 0007](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0007-topologia-operacional-api-worker.md)

O ADR 0011 está implementado. A CI de push na `main` arquiva os bootJARs após o check **Build e testes**. O workflow de publicação confere a execução, a tentativa, o SHA e os hashes antes de empacotar cada JAR verificado com o Dockerfile da aplicação. O Docker local continua compilando a partir do código-fonte. [ADR 0011](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md) · [Continuous Delivery](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md)

A publicação empacota os bootJARs da tentativa autorizada da CI. A guarda F01 reconcilia o pacote principal e os componentes Maven embutidos. A F02 vincula o relatório à configuração OCI da imagem efetiva. Achados `CRITICAL` no relatório bloqueiam a publicação. [ADR 0011](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md) · [Aceite da recuperação](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md#aceite-operacional-da-recuperação-do-ghcr)

- [ADR 0001 — Base de Controle e Escrituração assíncrona](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0001-base-controle-e-escrituracao-assincrona.md)
- [ADR 0002 — Intermediação e fronteiras de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0002-intermediacao-e-fronteiras-de-interoperabilidade.md)
- [ADR 0003 — Consolidação dos papéis da Signatária simulada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0003-consolidacao-papeis-signataria.md)
- [ADR 0008 — Imutabilidade da fotografia financeira da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0008-imutabilidade-da-fotografia-financeira-da-agenda.md)
- [ADR 0009 — Contrato RDE local e limites de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0009-contrato-rde-local-e-limites-de-interoperabilidade.md)
- [ADR 0010 — Autoridade temporal distribuída da Signatária](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0010-autoridade-temporal-distribuida-da-signataria.md)
- [ADR 0011 — Reaproveitamento dos bootJARs da CI na publicação GHCR](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md)
- [ADR 0012 — Simulação de desconto de duplicatas escriturais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0012-simulacao-de-desconto-de-duplicatas.md)
- [Índice de ADRs](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/README.md)

O MCP de Financiamento integra a API do Banco DUP. O adapter usa Streamable HTTP sem sessão no próprio executável e requer habilitação explícita no perfil local, com HTTPS e cadeia de segurança dedicada.

A CLI usa um `ChatModel` por execução. A inferência usa Ollama local ou, mediante habilitação explícita, OpenAI via HTTPS. A fronteira financeira da CLI é o MCP HTTPS local do Banco DUP. O Banco DUP aplica autorização e cálculo determinístico. A Signatária revalida o Opt-in. [Diagramas de arquitetura](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md) · [ADR 0015](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0015-provedores-llm-agente-financiamento.md)

### Avaliações de IA e controle de custos

O ADR 0018 integrou avaliações determinísticas do agente e do RAG regulatório. A CI usa modelos simulados. Os ensaios OpenAI exigem autorização explícita por experimento, dados fictícios e limites prévios de chamadas, tokens e custo. Ollama é o padrão local. O fallback automático para provedores faturáveis é proibido. [ADR 0018](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0018-ai-evals-reproduziveis.md)

## Observabilidade de IA

O Agente de Financiamento usa MCP HTTPS para chamar o Banco DUP e MCP stdio para a consulta regulatória explícita. O contexto W3C correlaciona etapas da interação e segue até a leitura RDE via HTTP. As CLIs produzem snapshots OpenMetrics optativos. A visualização usa Prometheus e Grafana, com uma TSDB por snapshot.

```mermaid
flowchart LR
    agente["CLI do agente"]
    banco["API Banco DUP"]
    sig["API Signatária"]
    reg["CLI regulatória"]
    snap["Snapshot OpenMetrics de uma JVM"]
    tsdb["Prometheus de replay · TSDB isolada"]
    gra["Grafana · Observabilidade de IA"]

    agente -->|"MCP HTTPS · traceparent"| banco
    banco -->|"RDE HTTP · traceparent"| sig
    agente -->|"MCP stdio · traceparent em params._meta"| reg
    agente -.->|"Coleta optativa"| snap
    reg -.->|"Coleta optativa"| snap
    snap -->|"Importação por promtool"| tsdb
    tsdb -->|"Datasource Prometheus"| gra
```

[Diagrama de observabilidade e implantação local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#observabilidade-de-ia-e-correlação-distribuída) · [Containers atuais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-atuais) · [Sequência da retomada financeira](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md#sequência-da-retomada-financeira) · [Spans sanitizados](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/evidencias/observabilidade/correlacao.md)

### Grafana com dados fictícios e modelos simulados

Os recortes mostram o custo estimado e os bloqueios de orçamento, as decisões do usuário antes da chamada MCP e os resultados das buscas e da síntese. A evidência foi obtida no Grafana local sobre snapshots das fixtures, com custo faturado zero.

![Grafana com inferência e orçamento simulados](https://raw.githubusercontent.com/Lildtz/duplicata-escritural-financiamento/fb6d5667f927814267df19685fd3a57ef4a1169d/docs/evidencias/observabilidade/ia-inferencia.png)

[Decisões e chamadas MCP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/evidencias/observabilidade/ia-financeiro.png) · [Recuperação e síntese](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/evidencias/observabilidade/ia-rag.png) · [Uso desconhecido](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/evidencias/observabilidade/ia-rag-uso.png) · [Validação e reprodução](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/evidencias/observabilidade/README.md)

## Arquitetura atual e alvo

As visões separam os executáveis e a persistência em uso das evoluções planejadas ou condicionadas.

<!-- Espelho Mermaid de docs/arquitetura.md#containers-atuais. -->

```mermaid
flowchart TB
    accTitle: Containers atuais do Banco DUP e da Signatária
    subgraph banco["Banco DUP"]
        dup["Financiamento API<br/>Spring Boot · JAR"]
        cli["Agente de Financiamento<br/>CLI local · bootJAR<br/>Premissas em memória no modo financeiro"]
        cli -->|"MCP HTTPS local · simulação após validação e confirmação"| dup
    end
    subgraph signataria["Signatária simulada"]
        sig["Signatária API<br/>Spring Boot · HTTP de negócio"]
        worker["Signatária Worker<br/>Spring Boot · agendadores e relay"]
        pg[("PostgreSQL<br/>schema escrituradora · V1 a V11")]
        sig -->|"SQL nativo via JPA · admissão idempotente da Escrituração<br/>JPA · acessos convencionais<br/>JDBC · Outbox, consultas e tempo"| pg
        worker -->|"JPA · execução<br/>SQL nativo via JPA · reserva de Escrituração<br/>JDBC · demais reservas, Outbox e tempo"| pg
        piloto[("Kafka interno<br/>piloto local optativo")]
        worker -.->|"publicação e consumo de disparos"| piloto
    end
    cli -->|"inferência financeira local"| ollama["Ollama local"]
    cli -->|"inferência financeira HTTPS opcional"| openai["OpenAI"]
    cli -->|"MCP stdio · modo regulatório com ambiente mínimo"| regulacao["Consulta regulatória · Java 21<br/>CLI ou subprocesso sob demanda"]
    regulacao -->|"busca lexical e evidências"| catalogo["Catálogo local de evidências regulatórias"]
    regulacao -->|"busca semântica optativa"| indice["Índice vetorial local reconstruível"]
    regulacao -->|"HTTP local · embeddings e síntese optativos"| ollama
    dup -->|"HTTP REST legado local<br/>GatewayRegistradoraHttp"| sig
    dup -->|"HTTP RDE local<br/>GatewayRdeHttp"| sig
```

[Containers atuais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-atuais)

<!-- Espelho Mermaid de docs/arquitetura.md#containers-alvo. -->

```mermaid
flowchart TB
    accTitle: Containers alvo com mensageria isolada por instituição
    subgraph banco["Banco DUP"]
        ba["E · Banco DUP API<br/>MCP · Transporte e ferramenta de simulação integrados"]
        bw["C · Papel Worker"]
        br["E · Adapter RDE<br/>componente interno"]
        bp[("C · PostgreSQL próprio")]
        bk[("C · Kafka próprio")]
        ba -->|"chamada interna"| br
        bw -->|"chamada interna"| br
        ba -.->|"JDBC futuro"| bp
        bw -.->|"JDBC futuro"| bp
        bw -.->|"publicação interna"| bk
        bk -.->|"consumo Kafka"| bw
    end
    subgraph signataria["Signatária simulada"]
        sa["E · Signatária API"]
        sw["E · Signatária Worker e relay"]
        sp[("E · PostgreSQL próprio<br/>Outbox dentro da base")]
        sk[("E · Kafka próprio<br/>piloto local")]
        sa -->|"SQL nativo via JPA · comando da Escrituração<br/>JPA · acessos convencionais<br/>JDBC · Outbox"| sp
        sw -->|"JPA · execução<br/>SQL nativo via JPA · reserva de Escrituração<br/>JDBC · relay"| sp
        sw -->|"publicação Kafka"| sk
        sk -->|"consumo Kafka"| sw
    end
    subgraph ia["Agente e capacidades de IA"]
        agente["E · Agente de Financiamento · CLI local<br/>Premissas em memória no modo financeiro"]
        ollama["E · Ollama local"]
        agente -->|"inferência financeira local"| ollama
        openai["E · OpenAI"]
        agente -->|"inferência financeira HTTPS opcional"| openai
        regulacao["E · Consulta regulatória · subprocesso sob demanda"]
        agente -->|"MCP stdio · modo regulatório com ambiente mínimo"| regulacao
        regulacao -->|"RAG optativo · embeddings e síntese"| ollama
        regulacao -->|"busca semântica optativa"| indice["E · Índice vetorial local"]
    end
    agente -->|"MCP HTTPS · simulação após validação e confirmação"| ba
    fontes["Documentação pública oficial"] -->|"curadoria fora da consulta"| catalogo["E · Catálogo local"]
    regulacao -->|"busca lexical offline"| catalogo
    br -->|"REST/HTTPS RDE"| sa
    classDef existente fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef condicionado fill:#ffedd5,stroke:#c2410c,stroke-dasharray:4 3,color:#431407
    class ba,br,sa,sw,sp,sk,agente,ollama,openai,regulacao,catalogo,indice existente
    class bw,bp,bk condicionado
```

E — Existente; P — Planejado; C — Condicionado.

[Containers alvo e legenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-alvo)

[Componentes do Banco DUP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#banco-dup) · [Componentes da Signatária](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#signatária) · [Implantação local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#implantação-local) · [Implantação futura](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#implantação-futura) · [Independência institucional e mensageria interna, ADR 0005](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0005-independencia-institucional-e-mensageria-interna.md) · [Papéis API e Worker, ADR 0007](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0007-topologia-operacional-api-worker.md)

## Fluxo de consulta e RAG

```mermaid
flowchart TD
    accTitle: Consulta regulatória e caminhos optativos do RAG
    cli["CLI regulatória"] --> lexical["Busca lexical e verificação da cobertura temporal"]
    agente["Agente · invocação --regulacao"] -->|"MCP stdio · subprocesso com ambiente mínimo"| lexical
    catalogo["Catálogo local revisado"] --> lexical
    lexical -->|"evidências com cobertura aplicável"| fichas["Evidências regulatórias rastreáveis"]
    lexical -->|"sem correspondência lexical e com índice configurado"| semantica["Busca semântica · data e limiar"]
    indice["Índice local vinculado ao catálogo e ao modelo"] --> semantica
    semantica -->|"embedding da pergunta"| ollama["Ollama local"]
    semantica -->|"evidências com similaridade igual ou superior ao limiar"| fichas
    lexical -->|"sem cobertura ou sem evidência no caminho lexical"| abstencao["Abstenção estruturada"]
    semantica -->|"evidência insuficiente ou recuperação indisponível"| abstencao
    fichas -->|"síntese solicitada"| sintese["Síntese contextualizada e validação de IDs"]
    sintese -->|"pergunta e até três evidências"| ollama
    fichas --> resultado["Resultado estruturado<br/>estado, revisão, evidências e síntese"]
    sintese -->|"afirmações referenciadas ou estado de abstenção ou falha"| resultado
    abstencao -->|"estado e revisão do catálogo"| resultado
```

[Consulta regulatória](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Consulta-regulatoria)
