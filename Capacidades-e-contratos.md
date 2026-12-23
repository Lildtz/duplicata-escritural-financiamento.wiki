# Capacidades e contratos

## Signatária simulada

| Capacidade integrada | Contrato ou guia |
| --- | --- |
| Escrituração Manual e IUD simulado | Recebimento idempotente, processamento durável e IUD local atribuído na efetivação. [Escrituração Manual](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/escrituracao-manual.md) · [Processamento assíncrono](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md) |
| Autorização e consulta legadas | Papéis de Sacador e Financiador, autorização vigente e consulta paginada. [Contrato legado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md) |
| Opt-in e Opt-out RDE | Sete operações HTTP locais que cobrem o ciclo da concessão e o acompanhamento dos comandos. [Opt-in RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md) |
| Agenda Online | Seis operações locais para solicitar uma Agenda, acompanhar o processamento, listar Agendas autorizadas, consultar o detalhe da Agenda, consultar o resumo da Carteira e buscar uma Duplicata por IUD. A leitura da fotografia e sua materialização dependem da concessão original. [Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md) |
| Disponibilidade | Avaliação registral interna e simulada, com origem, validade e tratamento de evidência insuficiente. A consulta HTTP de Duplicatas livres permanece planejada. [Fundamentos da Signatária](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/roadmap.md#entrega-54--fundamentos-da-signatária-rde-e-consulta-de-duplicatas) |

A listagem de Opt-ins aplica titularidade e filtros antes da paginação. A página e o total são lidos no mesmo snapshot, inclusive quando a página está vazia. A vigência civil usa `America/Sao_Paulo`, e o recibo fica disponível ao solicitante autenticado. [Referências e paginação](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md#referências-públicas-e-paginação)

### Consultas de Carteira e Duplicata por IUD

A 5.4.6.2 agrupa a fotografia por Unidade representada e soma o valor nominal. A 5.4.6.3 acrescenta principal remanescente, principal pago e efeitos registrais simulados. A fotografia exige prova para cada total e preserva medidas desconhecidas ou contraditórias. A equivalência com campos públicos da B3 ainda não foi comprovada. A fotografia permanece vinculada à autorização original e há distinção entre legado, desconhecimento e contradição. O resumo HTTP cobre a Carteira inteira. A busca exata por IUD aceita filtro de vencimento e pagina até um item, mantendo os totais integrais da Unidade. A leitura usa a concessão original e retorna 200 para insuficiência legítima por medida. [Consultas de Carteira](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#consultas-de-carteira) · [ADR 0009](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0009-contrato-rde-local-e-limites-de-interoperabilidade.md)

## Banco DUP

| Capacidade do Banco DUP | Uso e limite |
| --- | --- |
| Adapter RDE local | Operações individuais do Financiador sobre Opt-in, Opt-out, Agenda Online e Carteira. Um HTTP 4xx fora do contrato deixa o resultado do comando indeterminado. Fotografias legadas aceitam apenas medidas desconhecidas. A 5.4.8 compõe a jornada interna com submissão separada da retomada por leitura. [Adapter RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md) |
| Elegibilidade | Avaliação experimental de valor nominal e vencimento sobre uma página consultada. [Elegibilidade](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md) |
| Triagem nominal RDE por IUD | Serviço interno no perfil `local`. Avalia um IUD conhecido na data comercial da fotografia autorizada e preserva os estados das medidas financeiras e as falhas tipadas. Uma busca autorizada sem item retorna sem avaliação. O resultado se limita à elegibilidade nominal histórica. Disponibilidade jurídica, valor financiável e aprovação de crédito exigem evidências e decisões próprias. [Contrato de leitura](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#triagem-nominal-por-iud) |
| Seleção nominal RDE por IUDs | Seleção interna sobre até 10 IUDs distintos na mesma fotografia autorizada. A consulta em lote reconcilia o nominal com o resumo sob um orçamento global. A seleção ordena por vencimento e IUD e calcula a concentração por CNPJ completo do Sacado sobre o nominal selecionado. A cobertura se limita à lista solicitada. O Opt-out efetivado entre leituras bloqueia o GET seguinte e encerra a composição sem resultado parcial. [Consulta em lote](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#consulta-de-múltiplos-iuds) · [Seleção nominal](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md#seleção-nominal-de-múltiplos-iuds) |
| Simulação de desconto RDE | Caso de uso interno no perfil `local`. Exige saldo remanescente positivo comprovado e principal sob efeitos comprovado em zero para todos os IUDs selecionados. A disponibilidade jurídica exige avaliação própria. O líquido estimado é apresentado quando o IOF-Crédito é determinável dentro do recorte fiscal, a tarifa é conhecida, inclusive se for zero, e o resultado é positivo. O Opt-out efetivado durante o lote encerra a simulação sem valores parciais. [Contrato interno da simulação](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#simulação-de-desconto-por-iud) · [ADR 0012](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0012-simulacao-de-desconto-de-duplicatas.md) |
| Concentração nominal por Sacado | Distribuição do valor nominal de candidatas em posições históricas de Agendas simuladas. [Concentração](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/concentracao-nominal-por-sacado.md) |
| Histórico de Liquidações | Reconstrução de liquidações e estornos e cálculo de indicadores com cobertura validada. [Histórico de Liquidações](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/historico-liquidacoes.md) |
| Exposição de crédito contratada | Análise interna do saldo devedor de principal em posições simuladas. [Exposição de crédito](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/exposicao-credito-contratada.md) |

Os contratos da Signatária são consultáveis por OpenAPI e Swagger UI no perfil `local`. Os documentos públicos da B3 orientam o subconjunto simulado. Schemas oficiais restritos continuam sem verificação. [Execução local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md) · [Execução e testes](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#execução-e-testes) · [Lacunas contratuais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md#lacunas-contratuais-remanescentes)

### MCP de Financiamento

A ferramenta local `simular_desconto_duplicatas` avalia IUDs de uma fotografia autorizada. O Banco DUP verifica o vínculo provisionado entre Financiador, Sacador e Agenda antes da consulta RDE e executa a simulação em Java determinístico. [Contrato e autorização](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0013-transporte-e-seguranca-do-mcp-de-financiamento.md)

A CLI descobre o schema de `simular_desconto_duplicatas` e valida a proposta de argumentos. A descoberta MCP e a interpretação compartilham 30 s. A CLI executa até uma chamada da ferramenta após confirmação explícita, mantém a espera pelo usuário fora do prazo ativo e preserva o resultado estruturado do Banco DUP. Falhas de inferência encerram a execução sem reenvio ou fallback. [Guia da CLI](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md) · [Contrato MCP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0013-transporte-e-seguranca-do-mcp-de-financiamento.md)

A CLI guarda em memória por sessão apenas Agenda, lista ordenada de IUDs, taxa mensal, enquadramento de IOF e tarifa. A retomada exige comando explícito. Uma mudança no recorte exige um pedido completo. Cada interação redescobre o schema MCP, valida os argumentos e exige novo SIM. O Banco DUP revalida a autorização e relê a fotografia pela RDE. A Signatária revalida o Opt-in a cada leitura protegida. Recusa de acesso ou falha que possa representá-la limpa a memória. A consulta regulatória usa MCP stdio com ambiente mínimo em execução própria.

[Sequência da retomada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md#sequência-da-retomada-financeira) · [Fluxo regulatório](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#fluxo-de-consulta-e-rag)

### Consulta regulatória

O modo `--regulacao` aciona `consultar_regulacao` por MCP stdio em subprocesso local sob demanda. A entrada inclui pergunta, data de referência e síntese optativa. O resultado estruturado indica cobertura temporal, estado da recuperação, revisão do catálogo, evidências regulatórias no campo `fichas` e referências da síntese. O agente valida os schemas, limita o prazo e isola as credenciais de financiamento e OpenAI. [Consulta regulatória](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Consulta-regulatoria)

## Processamento durável e persistência

O piloto local da Escrituração opera em uma única JVM da Signatária e registra comando e Outbox na mesma transação. O consumidor Kafka e a varredura PostgreSQL usam a mesma máquina de estados. Ao reativar o piloto, o relay retoma a Outbox pendente. Admissões feitas com o piloto desativado seguem pela varredura PostgreSQL, sem publicação retroativa. [Piloto Kafka](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md#piloto-com-kafka) · [Ativação e desativação](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md#piloto-kafka-da-escrituração)

<!-- Espelho Mermaid de docs/processamento-assincrono-escrituracao.md#máquina-de-estados; copiar o bloco canônico antes de publicar. -->

```mermaid
stateDiagram-v2
    accTitle: Estados duráveis da Escrituração da Signatária
    direction TB
    [*] --> PENDENTE: recebimento confirmado
    PENDENTE --> EM_PROCESSAMENTO: reserva elegível
    PENDENTE --> FALHA_TECNICA: orçamento já esgotado
    EM_PROCESSAMENTO --> PENDENTE: retentativa com backoff
    EM_PROCESSAMENTO --> CONCLUIDO: efeito e conclusão
    EM_PROCESSAMENTO --> REJEITADO: rejeição de negócio
    EM_PROCESSAMENTO --> FALHA_TECNICA: erro permanente ou orçamento esgotado
    CONCLUIDO --> [*]
    REJEITADO --> [*]
    FALHA_TECNICA --> [*]
```

[Máquina de estados da Escrituração](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md#máquina-de-estados)

[Sequência atual da Escrituração](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md#sequência-atual-da-escrituração) · [Sequência planejada com Kafka e Outbox](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md#sequência-planejada-com-kafka) · [Sequência de leitura da Agenda concorrente com Opt-out](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agenda-online.md#sequência-de-leitura-concorrente-com-opt-out)

[ERD da Escrituração e autorização legada](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/modelo-de-dominio-e-dados.md#erd-da-escrituração-e-da-autorização-legada) · [ERD de Opt-in e Opt-out](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/modelo-de-dominio-e-dados.md#erd-de-opt-in-e-opt-out) · [ERD da Agenda Online](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/modelo-de-dominio-e-dados.md#erd-da-agenda-online)

[Política temporal da Escrituração, ADR 0004](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0004-politica-temporal-da-escrituracao.md) · [Publicação durável e idempotência, ADR 0006](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0006-publicacao-duravel-e-idempotencia.md)
