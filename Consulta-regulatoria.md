# Consulta regulatória

## Escopo

Consulta informativa de fichas sobre Opt-in, Opt-out e Agenda Online, com referências públicas, edição, localizador e cobertura temporal verificável. A busca lexical padrão funciona offline. O RAG optativo complementa a recuperação com embeddings locais e pode sintetizar as fichas recuperadas com referências rastreáveis. A falta de evidência ou de cobertura temporal pode resultar em abstenção. [Guia de consulta e fontes](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#fluxo-de-consulta-e-rag)

## Operação pelo agente

O modo explícito `--regulacao` inicia o servidor regulatório sob demanda e chama `consultar_regulacao` por MCP stdio. A simulação usa MCP HTTPS para chamar `simular_desconto_duplicatas` no Banco DUP. As duas jornadas mantêm contextos e credenciais isolados. [Execução local](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/agente-financiamento.md#consulta-regulat%C3%B3ria) · [Arquitetura e transportes](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/arquitetura.md#containers-atuais)

## Evidências e aceite

Os três incrementos foram aprovados em Code Review. Os builds offline passaram com 26 testes no agente e 50 no servidor regulatório, incluindo stdio real e modelos simulados. A CI pós-merge e a publicação das imagens da plataforma foram concluídas para a revisão de merge do PR #60. As CLIs são distribuídas para uso local. [Encerramento do ADR 0016](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/adr/0016-consulta-regulatoria-local.md#encerramento-da-entrega)

O aceite operacional com modelos reais inclui calibrar o limiar e comparar a recuperação em português, avaliar suporte factual e abstenção da síntese e medir RAM, paginação e latência em CPU. [Critérios da recuperação semântica](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#recupera%C3%A7%C3%A3o-sem%C3%A2ntica-optativa) · [Critérios da síntese](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/consulta-regulatoria.md#s%C3%ADntese-contextualizada-optativa)
