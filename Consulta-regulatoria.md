# Consulta regulatória

## Escopo

O usuário aciona a consulta por `--regulacao`. O catálogo fornece evidências regulatórias com referências, metadados de vigência documentada e cobertura temporal. A busca lexical é o caminho padrão. A busca semântica complementa a recuperação quando faltam correspondências lexicais e o índice está configurado. Se a síntese falhar, o resultado conserva as evidências recuperadas.

## Operação pelo agente

O modo explícito `--regulacao` inicia o servidor regulatório sob demanda e chama `consultar_regulacao` por MCP stdio. A simulação usa MCP HTTPS para chamar `simular_desconto_duplicatas` no Banco DUP. As duas jornadas mantêm contextos e credenciais isolados. [Execução local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md#consulta-regulat%C3%B3ria) · [Arquitetura e transportes](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-atuais)

## Fluxo de consulta e RAG

[Guia de consulta e fluxo de RAG](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#fluxo-de-consulta-e-rag)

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

## Evidências e aceite

Os três incrementos foram aprovados em Code Review. Os builds offline passaram com 26 testes no agente e 50 no servidor regulatório, incluindo stdio real e modelos simulados. A CI pós-merge e a publicação das imagens da plataforma foram concluídas para a revisão de merge do PR #60. As CLIs são distribuídas para uso local. [Encerramento do ADR 0016](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0016-consulta-regulatoria-local.md#encerramento-da-entrega)

O aceite operacional com modelos reais inclui calibrar o limiar e comparar a recuperação em português, avaliar suporte factual e abstenção da síntese e medir RAM, paginação e latência em CPU. [Critérios da busca semântica](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#busca-sem%C3%A2ntica-optativa) · [Critérios da síntese](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#s%C3%ADntese-contextualizada-optativa)

## Evidência de observabilidade de IA

O replay com modelo simulado registrou 22 consultas, 12 evidências recuperadas, uma síntese gerada e uma indisponível. O aceite operacional com modelos reais permanece pendente.

![Grafana com recuperação e síntese regulatória simuladas](https://raw.githubusercontent.com/Lildtz/duplicata-escritural-financiamento/fb6d5667f927814267df19685fd3a57ef4a1169d/docs/evidencias/observabilidade/ia-rag.png)

[Diagrama do fluxo regulatório e fontes](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#fluxo-de-consulta-e-rag) · [Critérios da busca semântica](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#busca-semântica-optativa)
