# Fluxo da duplicata

O projeto usa **recebível** para o conceito mais amplo e **duplicata
escritural** para o objeto registrado na Escrituração local, consultado e
avaliado pelo Banco DUP. A **operação de crédito** é o financiamento
formalizado e pertence à evolução planejada.

1. O sacador envia uma solicitação de Escrituração Manual à Signatária
   simulada. A Signatária registra o recebimento para processamento assíncrono.
2. O processamento cria a duplicata local quando as condições de
   Escrituração são atendidas.
3. O Banco DUP solicita autorização de consulta, e o sacador decide sobre
   a solicitação no fluxo simulado.
4. O Banco DUP consulta as duplicatas por página. A Signatária revalida a
   autorização ativa e vigente e o escopo permitido para o financiador.
5. O Banco DUP pode avaliar as duplicatas consultadas pela regra de
   elegibilidade. As análises históricas usam posições simuladas conforme
   os contratos de cada capacidade.

## Documentos do fluxo

- [Escrituração Manual](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/escrituracao-manual.md).
- [Processamento assíncrono de Escrituração](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/processamento-assincrono-escrituracao.md).
- [Autorização, consulta e integração HTTP](https://github.com/Lildtz/duplicata-escritural-financiamento/blob/main/docs/autorizacao-consulta.md).
- [Capacidades e contratos](https://github.com/Lildtz/duplicata-escritural-financiamento/wiki/Capacidades-e-contratos).
