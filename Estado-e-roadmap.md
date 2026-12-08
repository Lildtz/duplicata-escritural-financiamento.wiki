# Estado e roadmap

O [roadmap versionado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md) é a referência para o estado
das entregas, as evidências de validação e o planejamento.

- **Escrituração local e consulta autorizada.** A Signatária simulada
  recebe e processa solicitações de Escrituração. O Banco DUP consulta
  por HTTP conforme a autorização do sacador.
- **CI, observabilidade e publicação de imagens.** O projeto tem build
  automatizado, monitoramento local e publicação de imagens no GHCR. Consulte
  o [guia de Continuous Delivery](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md).
- **Análises internas do Banco DUP.** Elegibilidade e concentração nominal
  foram integradas pelos [PR #5](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/5) e [PR #7](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/7),
  respectivamente. O [PR #8](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/8) integrou o Histórico de
  Liquidações em `e0f3704`. O
  [CI pós-merge](https://github.com/Lildtz/duplicata-escritural-financiamento/actions/runs/46906139377) passou e o
  [workflow de publicação](https://github.com/Lildtz/duplicata-escritural-financiamento/actions/runs/46906851680) enviou as
  imagens do Banco DUP e da Signatária ao GHCR.

## Fundamentos da Signatária RDE

As entregas 5.4.1 a 5.4.4 estão concluídas. O
[PR #12](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/12)
é o marco funcional e o
[PR #13](https://github.com/Lildtz/duplicata-escritural-financiamento/pull/13)
encerrou a documentação na `main`. A baseline tem 950 testes Java aprovados
(497 do Banco DUP e 453 da Signatária), zero falhas, erros ou ignorados e
seis casos PromQL aprovados.
[CI pós-merge](https://github.com/Lildtz/duplicata-escritural-financiamento/actions/runs/48118473852) · [Publicação no GHCR](https://github.com/Lildtz/duplicata-escritural-financiamento/actions/runs/48119138933) · [Capacidades e contratos](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Capacidades-e-contratos)

## Próximos incrementos

| Frente | Situação |
| --- | --- |
| 5.4.5 e 5.4.6 — Agenda Online, Carteiras, Unidades e disponibilidade | Próximos incrementos. Agenda Online e Carteiras ainda aguardam implementação. A especificação 5.4.5.1 foi feita somente em leitura e aguarda revisão arquitetural e autorização de implementação. |
| 5.4.7 e 5.4.8 — Adapter RDE do Banco DUP e integração vertical | Planejados após as capacidades da Signatária. |
| Seleção de carteira e simulação financeira | Planejadas. |
| MCP Server e agente de financiamento com Spring AI | Planejados. |

[Entrega 5.4 no roadmap versionado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md#entrega-54--fundamentos-da-signatária-rde-e-consulta-de-duplicatas)
