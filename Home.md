# Plataforma de Duplicatas Escriturais

Antecipar recebíveis exige saber quais Duplicatas Escriturais existem, obter autorização para consultá-las e avaliar as candidatas a financiamento. Esta plataforma experimental simula o problema sob a perspectiva do **Banco DUP**, integrado a uma **Signatária simulada**.

Na `main`, a Signatária recebe e processa Escrituração Manual de forma durável, atribui IUD simulado e oferece consulta autorizada legada, Opt-in, Opt-out e Agenda Online. O Banco DUP avalia a elegibilidade das Duplicatas consultadas pelo REST legado. O Banco DUP usa o adapter da 5.4.7 e o serviço da 5.4.8 para compor a jornada interna do Financiador. [Adapter RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md) As análises de concentração nominal, Histórico de Liquidações e exposição de crédito usam posições históricas simuladas.

No perfil `local`, o Banco DUP simula o desconto de duplicatas selecionadas em uma fotografia autorizada. O cálculo usa saldo remanescente comprovado e apresenta líquido estimado quando há premissas fiscais suficientes e tarifa conhecida. [Contrato interno da simulação](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adapter-rde-banco-dup.md#simulação-de-desconto-por-iud)

O piloto local usa Kafka internamente para disparar a Escrituração e opera em uma única JVM da Signatária. O PostgreSQL preserva a recuperação quando o broker fica indisponível. [Piloto Kafka](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md#piloto-com-kafka)

- **Negócio e produto.** Conheça os participantes, as duas jornadas de autorização e as etapas futuras do crédito. [Fluxo da duplicata](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Fluxo-da-duplicata)
- **Recrutadores e gestores.** A plataforma demonstra idempotência, recuperação após falhas, autorização concorrente, testes de integração e entrega automatizada. [Estado e roadmap](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Estado-e-roadmap)
- **Engenharia e arquitetura.** Consulte as fronteiras institucionais, contratos e evidências para executar e avaliar o simulador. [Arquitetura](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Arquitetura) · [Capacidades e contratos](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Capacidades-e-contratos) · [Execução local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/infra/local/README.md) · [Contribuição](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/CONTRIBUTING.md)

A CLI do Banco DUP interpreta pedidos de simulação de desconto e solicita confirmação das premissas antes de chamar o MCP. Ollama local é o padrão. OpenAI é habilitado por configuração explícita para o piloto com dados fictícios. O aceite operacional com LLMs reais permanece pendente. [Guia da CLI](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md)

A consulta regulatória local oferece busca lexical, busca semântica e síntese optativas e integração ao agente via MCP stdio. O aceite operacional com modelos reais está pendente. [Consulta regulatória](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Consulta-regulatoria)

A CLI local oferece sessão financeira optativa com memória das últimas premissas. O usuário pode retomar uma simulação no mesmo recorte de Agenda e IUDs, com nova confirmação. A consulta regulatória tem invocação própria. A implementação técnica está integrada à main e o aceite com modelos reais permanece pendente. [Guia do agente](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md)

O dashboard de observabilidade de IA reúne inferência, orçamento e jornadas MCP e RAG. As capturas usam modelos simulados e dados fictícios. [Observabilidade de IA](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Arquitetura#observabilidade-de-ia) · [Glossário](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/glossario.md)

## Contexto da plataforma

<!-- Espelho Mermaid de docs/arquitetura.md#contexto-do-sistema; copiar o bloco canônico antes de publicar. -->

```mermaid
flowchart TB
    accTitle: Contexto do financiamento de duplicatas escriturais
    sacador["Sacador"] -->|"REST local · escrituração, aceite, recusa e Opt-out"| sig["Signatária simulada<br/>Escrituração, Registro e Agenda"]
    fin["Financiador no fluxo RDE local"] -->|"REST local · informe de Opt-in, Opt-out<br/>e solicitação e consulta da Agenda"| sig
    banco["Banco DUP<br/>Agente Financiador e análise própria"] -->|"REST legado local · autorização e consulta"| sig
    banco -->|"REST RDE local · operações individuais"| sig
    agente["Agente de Financiamento · CLI local<br/>Sessão financeira optativa"] -->|"MCP HTTPS · simulação confirmada"| banco
    agente -->|"inferência financeira local"| ollama["Ollama local"]
    agente -->|"inferência financeira HTTPS opcional"| openai["OpenAI"]
    agente -->|"MCP stdio · modo regulatório independente"| regulacao["Consulta regulatória local"]
    regulacao -->|"RAG optativo · embeddings e síntese"| ollama
    fontes["Fontes regulatórias oficiais"] -->|"curadoria fora da consulta"| catalogo["Catálogo local"]
    regulacao -->|"evidências regulatórias e busca lexical offline"| catalogo
```

[Contexto e demais visões](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#contexto-do-sistema)

[Jornada de negócio no README](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/README.md#negócio-e-produto)
