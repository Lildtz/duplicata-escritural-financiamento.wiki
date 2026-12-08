# Capacidades e contratos

## Banco DUP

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

## Fundamentos da Signatária RDE

- A **disponibilidade** é avaliada internamente a partir de evidências.
  O contrato HTTP completo de consulta de duplicatas livres permanece planejado.
- As **diretrizes de aderência** priorizam os contratos públicos da B3 e
  distinguem evidência oficial, interpretação e hipótese local.
  [Instruções de engenharia](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/AGENTS.md#aderência-aos-contratos-externos)
- **Opt-in e Opt-out RDE** têm sete endpoints HTTP locais e processamento
  assíncrono durável. A autorização depende da identidade dos participantes,
  da abrangência e da vigência. [Opt-in RDE](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md)
- O **IUD simulado** tem 20 caracteres e é atribuído pelo PostgreSQL na
  efetivação da Escrituração. As migrations V4 a V8 evoluem a persistência.
  A entrega preserva os UUIDs e os contratos HTTP legados. [Escrituração e IUD](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/escrituracao-manual.md#identificador-único-da-duplicata--entrega-5442)

A Signatária é simulada, sem integração real ou homologação com a B3 ou a
Núclea. Os schemas oficiais restritos seguem sem verificação. O algoritmo de
geração do IUD é local, sem garantia de interoperabilidade.
[Lacunas contratuais](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/opt-in-rde.md#lacunas-contratuais-remanescentes)
