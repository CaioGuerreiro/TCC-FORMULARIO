### 1. Visão Geral
O sistema é uma aplicação web desenvolvida em React que exibe informações de missões para professores e alunos. A aplicação tem um design responsivo e usa componentes personalizados.

### 2. Requisitos Funcionais (RF)
As seguintes funcionalidades devem ser implementadas:

*   Exibir informações da classe, como código, nome e quantidade de alunos.
*   Mostrar as missões disponíveis para a classe.
*   Permite ao professor visualizar os resultados dos alunos que concluíram as atividades do projeto.
*   Ao iniciar o sistema, exibe uma mensagem de boas-vindas com todas as informações necessárias.

### 3. Regras de Negócio (RN) e Validações
As seguintes regras devem ser implementadas:

*   A classe deve ter um código único.
*   A missão deve ter um título, uma descrição e um prazo de entrega.
*   O professor deve ter permissão para visualizar as informações da classe.
*   Os alunos devem concluir todas as atividades da missão antes de passar para a próxima.

### 4. Estrutura de Dados (Entradas/Saídas)
As seguintes estruturas de dados devem ser implementadas:

*   Classe:
    *   código
    *   nome
    *   quantidade de alunos
*   Missão:
    *   título
    *   descrição
    *   prazo de entrega
*   Professor:
    *   ID (chave primária)
    *   nome
    *   email
*   Aluno:
    *   ID (chave primária)
    *   nome
    *   email

