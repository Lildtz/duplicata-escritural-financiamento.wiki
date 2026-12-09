# Fluxo da duplicata

O **Sacador** emite a Duplicata. O **Sacado** é o devedor identificado nela. A **Signatária simulada** escritura as Duplicatas locais e controla o acesso pelos contratos do projeto. O **Financiador** solicita acesso e toma decisões de crédito em seu próprio contexto. O Banco DUP representa esse papel no fluxo legado.

| Conceito | Uso no projeto |
| --- | --- |
| Recebível e Duplicata | Recebível é o conceito amplo. Duplicata é o ativo escritural consultado e avaliado no simulador. |
| Opt-in e Opt-out | Concessão de acesso RDE com abrangência e vigência, e cancelamento dessa concessão. |
| Agenda Online | Fotografia produzida pela Signatária para a concessão original e o estabelecimento autorizado. |
| Carteira | Agrupa Duplicatas da Agenda. O detalhe da Agenda integrada expõe a referência lógica à Carteira. As consultas financeiras de Carteira e Unidades seguem em evolução. |
| Unidade de Duplicatas | É identificada pelo CNPJ completo do Sacador, pelo CNPJ completo do Sacado e pelo vencimento. A projeção estrutural, ainda na feature local, contabiliza apenas as Unidades representadas por Duplicatas materializadas na fotografia da Agenda. Unidades sem Duplicatas emitidas ficam fora desse recorte. [Modelo da Agenda](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#fronteiras-e-identidades) |

1. **Escrituração.** O Sacador envia sua solicitação. A Signatária grava um recibo durável, processa a solicitação e atribui IUD simulado à Duplicata efetivada. [Escrituração Manual](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/escrituracao-manual.md)
2. **Jornada legada.** O Banco DUP solicita autorização. O Sacador decide sobre a autorização ou a revoga. Cada página consultada exige Financiador beneficiário e autorização ativa e vigente. O Banco DUP pode avaliar a elegibilidade das Duplicatas consultadas. [Autorização e consulta](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md) · [Elegibilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md)
3. **Jornada RDE local.** O Financiador informa o Opt-in, o Sacador aceita ou recusa a concessão e o Financiador solicita e consulta a Agenda. Opt-out pode ser solicitado por cada papel pelas suas operações. O cancelamento efetivado bloqueia novos acessos vinculados à concessão original. [Opt-in e Opt-out](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md) · [Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md)
4. **Jornada futura de financiamento.** O consumo RDE pelo Banco DUP, a seleção de Carteira, a simulação e a contratação serão entregues conforme os casos de uso aprovados. [Roadmap](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md)

## Mapa dos papéis e da Agenda

<!-- Espelho Mermaid de docs/modelo-de-dominio-e-dados.md#mapa-conceitual; copiar o bloco canônico antes de publicar. -->

```mermaid
flowchart TB
    accTitle: Papéis, Duplicata, Unidade, Opt-in, Agenda e Carteira
    sacador["Sacador · cadastro local"] -->|"emite"| duplicata["Duplicata · fato escritural"]
    sacado["Sacado · identidade na emissão"] -->|"devedor identificado em"| duplicata
    sacador -->|"manifesta-se sobre"| optin["Opt-in RDE · autorização"]
    financiador["Financiador · participante autenticado"] -->|"informa Opt-in e é beneficiário"| optin
    financiador -->|"solicita e consulta"| agenda["Agenda Online · fotografia"]
    optin -->|"concessão original"| agenda
    duplicata -->|"pode compor itens da fotografia"| agenda
    agenda -->|"expõe referência à"| carteira["Carteira · representação lógica"]
    duplicata -.->|"chave por Sacador, Sacado e vencimento"| unidade["Unidade de Duplicatas · agrupamento"]
    carteira -.->|"projeção nominal da 5.4.6.2 · só na feature local"| unidade
```

[Mapa conceitual e referências públicas](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/modelo-de-dominio-e-dados.md#mapa-conceitual)

[Jornada de negócio no README](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#negócio-e-produto) · [Concorrência entre leitura da Agenda e Opt-out](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#sequência-de-leitura-concorrente-com-opt-out)
