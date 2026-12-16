# Gerar Mensagem de Mensalidade com Einstein

Projeto prático de Salesforce Flow para demonstrar como uma equipa administrativa pode selecionar uma mensalidade e gerar uma mensagem personalizada com IA, utilizando os dados do registo escolhido.

> **Contexto:** projeto demonstrativo desenvolvido numa Salesforce Developer Edition. Os registos e nomes usados nos testes são dados de exemplo.

## Objetivo

Reduzir o trabalho manual na preparação de mensagens sobre mensalidades, mantendo o conteúdo associado ao registo correto e adaptando a comunicação ao estado do pagamento.

## O que foi construído

- Um **Screen Flow** chamado `Gerar Mensagem de Mensalidade com Einstein`.
- Um componente **Choice Lookup** para o utilizador selecionar uma mensalidade.
- Um **Record Choice Set** (`Opcoes_Mensalidades`) baseado no objeto `Mensalidade`.
- Um elemento **Get Records** (`Buscar_Mensalidade`) que procura a mensalidade selecionada pelo seu ID.
- Uma ação de geração de resposta por IA, através do assistente `Assistente_de_Mensalidades_SL` e da ação `Gerar Mensagem de Mensalidade`.
- Um ecrã final que apresenta a resposta gerada pelo Einstein.

## Como funciona

1. O utilizador inicia o Screen Flow.
2. O componente **Selecionar Mensalidade** apresenta as mensalidades disponíveis.
3. O utilizador escolhe um registo.
4. **Buscar Mensalidade** recupera o registo cujo `Record ID` corresponde ao valor selecionado.
5. O registo recuperado é enviado para a ação de geração de resposta.
6. A resposta gerada é apresentada no ecrã final.

### Lógica principal

O filtro do elemento `Buscar Mensalidade` foi configurado assim:

| Campo | Operador | Valor |
|---|---|---|
| `Record ID` | `Equals` | `Lookup_Mensalidade.selectedChoiceValues` |

A escolha é configurada para devolver o **ID** do registo como valor (`Choice Value = Id`). Isto permite que o fluxo procure dinamicamente a mensalidade escolhida, em vez de depender de uma referência fixa como `MENS-003`.

## Componentes Salesforce

| Elemento | Tipo | Responsabilidade |
|---|---|---|
| `Selecionar Mensalidade` | Screen / Choice Lookup | Receber a escolha do utilizador |
| `Opcoes_Mensalidades` | Record Choice Set | Criar as opções a partir dos registos de Mensalidade |
| `Buscar Mensalidade` | Get Records | Recuperar o registo selecionado pelo ID |
| `Gerar Mensagem de Mensalidade` | Action / Generate Prompt Response | Gerar o texto com base nos dados da mensalidade |
| `Mensagem Gerada pelo Einstein` | Screen / Display Text | Mostrar a resposta gerada |

## Testes realizados

Foram executados testes no Debug do Flow com registos de exemplo:

| Cenário | Resultado observado |
|---|---|
| Mensalidade paga | Mensagem identificou o pagamento como pago, com valor de 50,00 € e vencimento apresentado no registo |
| Mensalidade atrasada | Mensagem identificou a mensalidade como atrasada, com valor de 50,00 € e vencimento de 12/10/2026 |
| Recuperação dinâmica do registo | Debug confirmou que o Get Records encontrou registos usando `Lookup_Mensalidade.selectedChoiceValues` como ID |

As capturas de ecrã correspondentes estão na pasta [`evidencias/`](evidencias/).

## Estado

**Versão V3 ativa**, com confirmação visual da ativação no Salesforce em 16/12/2026.

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── arquitetura.md
│   └── testes.md
└── evidencias/
    ├── 01-selecao-mensalidade.png
    ├── 02-configuracao-filtro-id.png
    ├── 03-busca-registo-confirmada.png
    ├── 04-teste-mensagem-paga.png
    ├── 05-teste-mensagem-atrasada.png
    └── 06-fluxo-v3-ativado.png
```

## Limitações e próximos passos

- Os testes documentados cobrem os cenários pago e atrasado e a recuperação dinâmica do registo.
- Ainda não estão documentados testes para mensalidades canceladas, seleção sem resultados ou outros estados.
- O repositório contém documentação e evidências visuais; não contém um pacote de metadados Salesforce exportado. Para reproduzir o Flow noutra org, será necessário recriar ou exportar os elementos através das ferramentas Salesforce apropriadas.
- Próxima evolução possível: melhorar o tratamento de estados adicionais e acrescentar validações para garantir que a mensagem é adequada a cada situação.

## Competências demonstradas

`Salesforce Flow Builder` · `Screen Flow` · `Get Records` · `Record Choice Set` · `Prompt / AI Action` · `Debug` · `Testes de automação` · `Documentação técnica`
