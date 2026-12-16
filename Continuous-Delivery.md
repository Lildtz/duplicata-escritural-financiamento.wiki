# Continuous Delivery

O check obrigatório **Build e testes** executa o build completo e o PromQL. O paralelismo entre módulos Gradle foi aprovado e integrado pelo PR #39, com execução serial dentro de cada suíte. [Aceite, tempos e limites](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md#aceite-operacional-e-encerramento)

A CI aprovada de push na `main` fornece os bootJARs ao workflow de publicação no GHCR. O Banco DUP, a API e o Worker da Signatária têm imagens próprias. O par da Signatária vem da mesma revisão e tentativa autorizadas. [Guia de Continuous Delivery](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md) · [ADR 0011](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0011-reaproveitamento-dos-bootjars-da-ci-na-publicacao-ghcr.md)

O deployment remoto segue postergado. [Estado e roadmap](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Estado-e-roadmap) · [Estado da entrega 4.5.3](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/continuous-delivery.md#453--deployment-remoto-postergado)
