# Capacidades e contratos

Estas capacidades do Banco DUP estão integradas à `main` e são usadas
internamente no ambiente simulado. As regras e os limites de cada análise
estão nos documentos versionados.

| Capacidade | Uso | Documento técnico |
| --- | --- | --- |
| Elegibilidade | Avalia duplicatas consultadas a partir do valor nominal e do vencimento. | [Elegibilidade de duplicatas](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/elegibilidade-duplicatas.md) |
| Concentração nominal por sacado | Mostra como o valor nominal das duplicatas candidatas se distribui entre sacados numa posição histórica de agendas simulada. | [Concentração nominal por sacado](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/concentracao-nominal-por-sacado.md) |
| Histórico de Liquidações | Reconstrói liquidações e estornos, valida a completude do histórico simulado e calcula amortização até o vencimento por sacador e quitação pontual sustentada por sacado. | [Histórico de Liquidações](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/historico-liquidacoes.md) |

O [contrato de autorização e consulta](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md)
descreve os papéis, o escopo autorizado e a paginação da integração HTTP
com a Signatária simulada.

A integração do histórico com uma fonte real depende de autoridade da
origem, autorização e cobertura demonstrável. Seleção de carteira,
simulação financeira e formalização de crédito são evoluções previstas.
Veja [Estado e roadmap](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Estado-e-roadmap).
