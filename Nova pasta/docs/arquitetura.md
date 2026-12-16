# Arquitetura do Flow

## Tipo

Screen Flow: `Gerar Mensagem de Mensalidade com Einstein` (V3).

## Sequência

```text
Start
  |
  v
Selecionar Mensalidade (Screen / Choice Lookup)
  |
  v
Buscar Mensalidade (Get Records)
  |
  v
Gerar Mensagem de Mensalidade (Generate Prompt Response)
  |
  v
Mensagem Gerada pelo Einstein (Screen / Display Text)
  |
  v
End
```

## Seleção e recuperação do registo

O componente Choice Lookup utiliza o Record Choice Set `Opcoes_Mensalidades`, baseado no objeto `Mensalidade`. O valor da escolha é o `Id` do registo. O Get Records filtra `Record ID Equals {!Lookup_Mensalidade.selectedChoiceValues}` e guarda o primeiro registo encontrado, armazenando automaticamente os campos disponíveis para o utilizador.

## Geração da resposta

A ação `Assistente_de_Mensalidades_SL` recebe o registo recuperado por `Buscar Mensalidade`. A saída `Prompt Response` é apresentada no componente Display Text do ecrã final.

A constante `Idioma_Portugues` é utilizada como entrada de idioma na ação, conforme a configuração apresentada durante a construção.
