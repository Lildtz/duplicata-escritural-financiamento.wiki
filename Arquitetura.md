# Arquitetura

A plataforma reúne duas aplicações Spring Boot. Cada uma mantém seus
modelos e as responsabilidades do seu contexto.

- **Banco DUP.** Representa o agente financiador simulado. Solicita
  autorização, consulta duplicatas e executa análises internas de
  elegibilidade, concentração nominal e histórico de liquidações.
- **Signatária simulada.** Mantém a Escrituração local, processa solicitações
  e controla a autorização e a consulta de duplicatas sob sua responsabilidade.
  Registro regulatório e interoperabilidade fazem parte da evolução planejada.

O Banco DUP acessa a Signatária simulada por HTTP via
`GatewayRegistradora`. A aplicação da Signatária mantém a persistência de
Escrituração. A consulta autorizada atravessa essa fronteira por um contrato
de integração. Para concentração e liquidações, os cenários históricos do
Banco DUP usam posições simuladas.

## Decisões versionadas

- [ADR 0001 — Base de Controle e escrituração assíncrona](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0001-base-controle-e-escrituracao-assincrona.md).
- [ADR 0002 — Intermediação e fronteiras de interoperabilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0002-intermediacao-e-fronteiras-de-interoperabilidade.md).
- [ADR 0003 — Consolidação dos papéis da Signatária simulada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0003-consolidacao-papeis-signataria.md).

O [índice de ADRs](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/README.md) contextualiza as decisões e
seu estado. Para seguir a jornada das aplicações, veja
[Fluxo da duplicata](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Fluxo-da-duplicata).
