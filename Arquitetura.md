# Arquitetura

O monorepo produz dois executáveis Spring Boot. O **Banco DUP** (`duplicata-escritural-financiamento-api`) solicita autorização, consulta Duplicatas e executa suas análises. A **Signatária simulada** (`duplicata-escritural-signataria-api`) mantém a Escrituração e o Registro simulado, com PostgreSQL, migrations Flyway e agendadores locais para os processamentos duráveis.

O Banco DUP usa `GatewayRegistradora` e `GatewayRegistradoraHttp` para consumir o REST legado autorizado. Cada instituição controla seus modelos e dados. O acesso a Duplicatas, a vigência do Opt-in e a materialização da Agenda são decididos pela Signatária. Roteamento, descoberta de participantes e interoperabilidade ficam fora da responsabilidade do Banco DUP. [Integração HTTP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md) · [Escrituração durável](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md) · [Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md)

A Signatária expõe o resumo da Carteira e a busca de Duplicata por IUD no perfil local. As duas rotas compõem os dados nominais e financeiros da mesma fotografia sob o lock do Opt-in original. A V10 distingue fotografias legadas e preserva insuficiência ou contradição por medida. [Consultas de Carteira](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#consultas-de-carteira)

A Signatária usa Spring Data JPA nas operações convencionais do Opt-in. A Agenda adquire o lock compartilhado por JPA, e o Opt-out usa `FOR UPDATE` nativo para manter a exclusão contra `FOR KEY SHARE`. A escrita do Opt-in e a conclusão do comando via JDBC compartilham uma transação. [Autorização e concorrência](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#autorização-e-concorrência)

Na materialização da Agenda, a Escrituração usa `JdbcClient` para projetar em uma instrução PostgreSQL somente os fatos necessários do JSONB. A leitura ocorre na transação que mantém o lock do Opt-in original. [Guia da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#fronteiras-e-identidades)

As filas de Opt-in e Agenda usam JDBC para receber comandos, reservar trabalho e confirmar transições condicionais. Na Agenda, a inserção em lote e a conclusão da fotografia confirmam na mesma transação sob o Opt-in original. [Comandos de Opt-in](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md#processamento-interno-dos-comandos) · [Processamento da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#processamento-assíncrono)

O diagrama do README mostra os papéis do Sacador e do Financiador nas jornadas legada e RDE. O guia de observabilidade reúne logs, métricas, tracing e diagnóstico local. [Diagrama das jornadas](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#negócio-e-produto) · [Observabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/observabilidade.md)

O Banco DUP também dispõe da porta interna `GatewayRde` para operar com o subconjunto local. A 5.4.8 acrescenta um serviço interno para correlacionar recibos e compor a fotografia por leituras limitadas. [Jornada RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#jornada-do-financiador) Kafka fica restrito à instituição que o operar. [Adapter RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md) Bancos, clusters, tópicos, Outbox, Inbox e modelos de domínio pertencem à sua instituição. O piloto local de Escrituração usa Kafka e Outbox em uma única JVM da Signatária. A separação operacional de API e Worker permanece planejada. Interoperabilidade depende de caso de uso e aprovação. [Roadmap versionado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md)

A Signatária usa `clock_timestamp()` do próprio PostgreSQL para reservas, retentativas, vigência e autorização na Escrituração, Outbox, Opt-in, Opt-out, Agenda e autorização legada. O corte de Escrituração e Outbox é conjunto. O relógio civil do primário opera sem garantia de monotonicidade. Ajustes de hora e trocas de primário podem adiantar ou fazer regredir o tempo. O fencing protege contra tentativas substituídas. Após uma troca, confira a sincronização e o marco temporal antes da retomada. Diante de regressão ou desvio relevante, suspenda as decisões afetadas e reconcilie os efeitos. [ADR 0010](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0010-autoridade-temporal-distribuida-da-signataria.md) · [PR #32](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/32) · [Corte e rollback](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md#corte-e-rollback-da-autoridade-temporal) · [Sincronização e regressão do primário](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md#sincronização-e-regressão-do-relógio-do-primário)

O ADR 0011 está implementado. A CI de push na `main` arquiva os bootJARs após o check **Build e testes**. O workflow de publicação confere a execução, a tentativa, o SHA e os hashes antes de empacotar cada JAR verificado com o Dockerfile da aplicação. O Docker local continua compilando a partir do código-fonte. [ADR 0011](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md) · [Continuous Delivery](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md)

- [ADR 0001 — Base de Controle e Escrituração assíncrona](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0001-base-controle-e-escrituracao-assincrona.md)
- [ADR 0002 — Intermediação e fronteiras de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0002-intermediacao-e-fronteiras-de-interoperabilidade.md)
- [ADR 0003 — Consolidação dos papéis da Signatária simulada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0003-consolidacao-papeis-signataria.md)
- [ADR 0008 — Imutabilidade da fotografia financeira da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0008-imutabilidade-da-fotografia-financeira-da-agenda.md)
- [ADR 0009 — Contrato RDE local e limites de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0009-contrato-rde-local-e-limites-de-interoperabilidade.md)
- [ADR 0010 — Autoridade temporal distribuída da Signatária](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0010-autoridade-temporal-distribuida-da-signataria.md)
- [ADR 0011 — Reaproveitamento dos bootJARs da CI na publicação GHCR](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md)
- [Índice de ADRs](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/README.md)

## Arquitetura atual e alvo

As visões separam os executáveis e a persistência em uso das evoluções planejadas ou condicionadas.

<!-- Vista de docs/arquitetura.md#containers-atuais com rótulos de persistência detalhados conforme docs/roadmap.md. -->

```mermaid
flowchart TB
    accTitle: Containers atuais do Banco DUP e da Signatária
    subgraph banco["Banco DUP"]
        dup["Financiamento API<br/>Spring Boot · JAR"]
    end
    subgraph signataria["Signatária simulada"]
        sig["Signatária API<br/>Spring Boot · JAR<br/>HTTP e agendadores locais<br/>piloto limitado a uma JVM"]
        pg[("PostgreSQL<br/>schema escrituradora · V1 a V11")]
        sig -->|"JPA · processamento da Escrituração e agregado Opt-in<br/>SQL nativo via JPA · admissão idempotente da Escrituração<br/>JDBC · Outbox, filas de Opt-in e Agenda, projeção e fotografia"| pg
        piloto[("Kafka interno<br/>piloto local optativo")]
        sig -.->|"disparos de Escrituração"| piloto
    end
    dup -->|"HTTP REST legado local<br/>GatewayRegistradoraHttp"| sig
    dup -->|"HTTP RDE local<br/>GatewayRdeHttp"| sig
```

[Containers atuais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-atuais)

<!-- Vista de docs/arquitetura.md#containers-alvo com rótulos de persistência detalhados conforme docs/roadmap.md. -->

```mermaid
flowchart TB
    accTitle: Containers alvo com mensageria isolada por instituição
    subgraph banco["Banco DUP"]
        ba["E · Banco DUP API"]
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
        sw["P · Papel Worker e relay"]
        sp[("E · PostgreSQL próprio<br/>Outbox dentro da base")]
        sk[("E · Kafka próprio<br/>piloto local")]
        sa -->|"SQL nativo via JPA · comando da Escrituração<br/>JDBC · Outbox"| sp
        sw -->|"JDBC · relay<br/>JPA · processamento da Escrituração"| sp
        sw -->|"publicação Kafka"| sk
        sk -->|"consumo Kafka"| sw
    end
    subgraph ia["Capacidades futuras"]
        agente["P · Agente de IA financiador"]
        mcp["P · MCP de financiamento"]
        regulacao["P · Regulation MCP Server"]
        agente -.->|"MCP"| mcp
        agente -.->|"MCP"| regulacao
    end
    mcp -.->|"API do Banco DUP"| ba
    regulacao -.->|"consulta a fontes oficiais"| fontes["Documentação pública"]
    br -->|"REST/HTTPS RDE"| sa
    classDef existente fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef planejado fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef condicionado fill:#ffedd5,stroke:#c2410c,stroke-dasharray:4 3,color:#431407
    class ba,br,sa,sp,sk existente
    class sw,agente,mcp,regulacao planejado
    class bw,bp,bk condicionado
```

E — Existente; P — Planejado; C — Condicionado.

[Containers alvo e legenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-alvo)

[Componentes do Banco DUP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#banco-dup) · [Componentes da Signatária](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#signatária) · [Implantação local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#implantação-local) · [Implantação futura](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#implantação-futura) · [Independência institucional e mensageria interna, ADR 0005](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0005-independencia-institucional-e-mensageria-interna.md) · [Papéis API e Worker, ADR 0007](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0007-topologia-operacional-api-worker.md)
