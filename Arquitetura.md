# Arquitetura

O monorepo produz dois executáveis Spring Boot. O **Banco DUP** (`duplicata-escritural-financiamento-api`) solicita autorização, consulta Duplicatas e executa suas análises. A **Signatária simulada** (`duplicata-escritural-signataria-api`) mantém a Escrituração e o Registro simulado, com PostgreSQL, migrations Flyway e agendadores locais para os processamentos duráveis.

O Banco DUP usa `GatewayRegistradora` e `GatewayRegistradoraHttp` para consumir o REST legado autorizado. Cada instituição controla seus modelos e dados. O acesso a Duplicatas, a vigência do Opt-in e a materialização da Agenda são decididos pela Signatária. Roteamento, descoberta de participantes e interoperabilidade ficam fora da responsabilidade do Banco DUP. [Integração HTTP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md) · [Escrituração durável](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md) · [Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md)

O diagrama do README mostra os papéis do Sacador e do Financiador nas jornadas legada e RDE. O guia de observabilidade reúne logs, métricas, tracing e diagnóstico local. [Diagrama das jornadas](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#negócio-e-produto) · [Observabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/observabilidade.md)

A evolução prevê adapter REST/HTTPS RDE para o Banco DUP e Kafka exclusivamente interno a cada instituição. Bancos, clusters, tópicos, Outbox, Inbox e modelos de domínio pertencem à sua instituição. A Signatária planeja testar o piloto de Escrituração com Kafka e Outbox e, depois, separar operacionalmente API e Worker no mesmo artefato. Interoperabilidade depende de caso de uso e aprovação. [Roadmap versionado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md)

- [ADR 0001 — Base de Controle e Escrituração assíncrona](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0001-base-controle-e-escrituracao-assincrona.md)
- [ADR 0002 — Intermediação e fronteiras de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0002-intermediacao-e-fronteiras-de-interoperabilidade.md)
- [ADR 0003 — Consolidação dos papéis da Signatária simulada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0003-consolidacao-papeis-signataria.md)
- [Índice de ADRs](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/README.md)
