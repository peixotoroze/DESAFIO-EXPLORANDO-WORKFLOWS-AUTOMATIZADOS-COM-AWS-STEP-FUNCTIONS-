# DESAFIO-EXPLORANDO-WORKFLOWS-AUTOMATIZADOS-COM-AWS-STEP-FUNCTIONS-
DOCUMENTAR O CONTEÚDO DAS AULAS

Desafio: Explorando Workflows Automatizados com AWS Step Functions

o objetivo desse repositório é documentar o aprendizado durante as aulas "Explorando Workflows Automatizados com AWS Step Functions".  
Durante as aulas e pesquisas, foi possivel aprender que:
O AWS Step Functions facilita a criação de processos automatizados complexos;
É possível reduzir o código das funções Lambda, deixando a lógica de fluxo a cargo do Step Functions;
O painel visual permite identificar falhas e tempos de execução com mais clareza;
Step Functions é ideal para pipelines de dados, automações administrativas e integrações entre serviços AWS.

 Mas o que é o AWS Step Functions?

O **AWS Step Functions** é um serviço da AWS que permite **criar, visualizar e executar fluxos de trabalho (workflows)** compostos por múltiplos serviços, como **Lambda**, **SNS**, **SQS**, **DynamoDB**, entre outros.

Com ele, é possível coordenar diferentes tarefas de forma visual, automatizada e escalável — sem precisar gerenciar servidores ou lógica de orquestração manualmente.

| Conceito | Descrição |
|-----------|------------|
| **Step Function** | Coordena fluxos de trabalho entre vários serviços AWS |
| **State Machine** | Representa o fluxo completo de execução |
| **Task State** | Define uma tarefa a ser executada, como chamar uma função Lambda |
| **Choice State** | Permite criar ramificações (condições) dentro do fluxo |
| **Parallel State** | Executa múltiplas tarefas simultaneamente |
| **Catch / Retry** | Gerencia erros e tentativas automáticas de execução |
| **Amazon States Language (ASL)** | Linguagem JSON usada para definir os workflows |

onde usar:
Fluxos de Machine Learning: Automatizar as etapas de coleta, treino, avaliação e implantação de modelos de IA.
Vantagens para o Desenvolvedor
Menos Código de Orquestração: Reduz a necessidade de escrever e manter código para gerenciar a lógica do fluxo, retries e timeouts.
Clareza e Manutenção: O diagrama visual torna os fluxos de trabalho complexos fáceis de entender e depurar.
Escalabilidade: Escala automaticamente para gerenciar milhares de execuções simultâneas.
Pipelines de Dados e ETL: Gerenciar o fluxo de extração, transformação e carregamento de dados.
Processamento de Pedidos: Orquestrar o fluxo de pedidos em e-commerce (pagamento, estoque, envio, notificação).
Microsserviços: Coordenar múltiplas funções Lambda ou contêineres em uma transação de negócios.


Exemplo de Workflow

Exemplo de **definição JSON** de um workflow simples com duas funções Lambda executadas em sequência:

```json
{
  "Comment": "Exemplo de Step Function com duas tarefas Lambda",
  "StartAt": "Lambda1",
  "States": {
    "Lambda1": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:ID:function:minhaFuncao1",
      "Next": "Lambda2"
    },
    "Lambda2": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGIAO:ID:function:minhaFuncao2",
      "End": true
    }
  }
}


