# Salesforce CRM | Gestão de Mensalidades com Einstein AI

Projeto prático desenvolvido em **Salesforce Developer Edition**, com o objetivo de demonstrar a utilização de Salesforce Flow Builder, automação de processos, gestão de dados e inteligência artificial aplicada a um processo administrativo.

## 1. Objetivo do projeto

Desenvolver uma solução que permita consultar mensalidades e gerar mensagens personalizadas de acordo com o estado do pagamento, reduzindo tarefas manuais e facilitando a comunicação administrativa.

## 2. Funcionalidades desenvolvidas

### Gestão de mensalidades
- Criação de um objeto personalizado `Mensalidade`.
- Registo de valores, datas de vencimento, estado do pagamento e aluno associado.
- Utilização de dados de exemplo para testes.

### Automação com Salesforce Flow Builder
- Atualização automática da data de pagamento quando uma mensalidade passa para o estado **Pago**.
- Verificação diária de mensalidades pendentes com data de vencimento ultrapassada.
- Atualização automática do estado para **Atrasado**.

### Geração de mensagens com Einstein AI
- Criação de um Screen Flow para selecionar uma mensalidade.
- Utilização de Choice Lookup para seleção dinâmica do registo.
- Pesquisa do registo selecionado através de Get Records.
- Integração com uma ação de IA para gerar uma mensagem personalizada em português.
- Apresentação da resposta no ecrã do utilizador.

## 3. Funcionamento do fluxo com IA

O processo segue esta sequência:

1. O utilizador seleciona uma mensalidade.
2. O Salesforce identifica o registo através do respetivo ID.
3. O fluxo recupera os dados da mensalidade.
4. A ação Einstein AI gera uma mensagem com base nos dados encontrados.
5. A mensagem é apresentada ao utilizador.

## 4. Testes realizados

Foram realizados testes com diferentes estados de pagamento:

| Cenário | Resultado |
|---|---|
| Mensalidade paga | Mensagem gerada em português |
| Mensalidade atrasada | Mensagem de regularização gerada |

Os testes demonstraram a recuperação dinâmica dos registos e a geração de mensagens de acordo com os dados selecionados.

## 5. Evidências do projeto

### Seleção da mensalidade
![Seleção da mensalidade](evidencias/01-selecao-mensalidade.png)

### Configuração do filtro por ID
![Configuração do filtro](evidencias/02-configuracao-filtro-id.png)

### Confirmação da pesquisa do registo
![Pesquisa do registo](evidencias/03-busca-registo-confirmada.png)

### Teste com mensalidade paga
![Teste mensalidade paga](evidencias/04-teste-mensagem-paga.png)

### Teste com mensalidade atrasada
![Teste mensalidade atrasada](evidencias/05-teste-mensagem-atrasada.png)

### Ativação do fluxo V3
![Fluxo V3 ativado](evidencias/06-fluxo-v3-ativado.png)

## 6. Documentação técnica

- [Arquitetura do fluxo](docs/arquitetura.md)
- [Documentação dos testes](docs/testes.md)

## 7. Tecnologias e competências demonstradas

- Salesforce CRM
- Salesforce Flow Builder
- Screen Flow
- Record Choice Set
- Choice Lookup
- Get Records
- Automação de processos
- Einstein AI e Prompt Builder
- Testes e validação de fluxos
- Git e GitHub

## 8. Limitações do projeto

Este é um projeto demonstrativo desenvolvido em Salesforce Developer Edition, com dados fictícios.

A funcionalidade de IA gera e apresenta mensagens no Salesforce, mas não realiza o envio automático por email ou outros canais externos.

O repositório contém documentação e evidências do projeto, não um pacote de metadados pronto para importação no Salesforce.

---

**Projeto desenvolvido para aprendizagem prática e demonstração de competências em Salesforce CRM.**
