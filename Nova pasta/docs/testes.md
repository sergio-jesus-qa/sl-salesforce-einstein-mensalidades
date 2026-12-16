# Evidências de teste

## 1. Recuperação dinâmica

O Debug do elemento `Buscar Mensalidade` apresentou o filtro `Id Equals {!Lookup_Mensalidade.selectedChoiceValues}` e o resultado `Successfully found records`.

Ver: `../evidencias/03-busca-registo-confirmada.png`.

## 2. Mensalidade paga

A resposta gerada identificou a mensalidade como paga, incluindo o valor de 50,00 € e a data de vencimento mostrada no registo de teste.

Ver: `../evidencias/04-teste-mensagem-paga.png`.

## 3. Mensalidade atrasada

A resposta gerada identificou a mensalidade como atrasada e solicitou a regularização do pagamento. O exemplo apresentado tinha valor de 50,00 € e vencimento em 12/10/2026.

Ver: `../evidencias/05-teste-mensagem-atrasada.png`.

## 4. Ativação

A versão V3 apresentou o estado `Active` e a confirmação `Your automation was activated`.

Ver: `../evidencias/06-fluxo-v3-ativado.png`.

## Fora do âmbito dos testes registados

Não há evidência neste conjunto de capturas para cenários de mensalidade cancelada, registo inexistente, ausência de seleção ou todos os estados possíveis. Esses testes devem ser acrescentados antes de afirmar cobertura completa.
