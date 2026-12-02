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

O roadmap reúne a evolução do domínio de financiamento e as dependências
para Registro regulatório, interoperabilidade e integração do histórico
com fonte autorizada. Para detalhes das análises disponíveis, consulte
[Capacidades e contratos](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Capacidades-e-contratos).
