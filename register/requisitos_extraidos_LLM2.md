### 1. Visão Geral
* **Objetivo Principal:** O objetivo principal do sistema é realizar o registro de novos usuários, garantindo a validação de informações e a criação de uma conta de usuário de forma segura.
* **Dependências/Integrações:** O sistema importa bibliotecas e módulos como React, Django, Django Rest Framework, `django.contrib.auth`, `mangoo.gamification.models`, `mangoo.users.enums` e `mangoo.currency.services` para realizar tarefas como validação de formulários, autenticação e criação de contas de usuário.

### 2. Requisitos Funcionais (RF)
* **RF01:** O sistema deve validar a autenticação do usuário antes de processar a requisição. [Método: `handleRegistrationStudent`]
* **RF02:** O sistema deve criar uma nova conta de usuário com as informações fornecidas. [Método: `create` da classe `UserCreateSerializer`]
* **RF03:** O sistema deve enviar um e-mail de boas-vindas para o novo usuário. [Método: `notify_new_user` da classe `UserCreateSerializer`]
* **RF04:** O sistema deve redirecionar o usuário para a página de login após a criação da conta. [Método: `onCloseAlertModal`]
* **RF05:** O sistema deve criar e salvar um usuário com o email e senha fornecidos. [Método: `_create_user`]
* **RF06:** O sistema deve criar e salvar um usuário regular. [Método: `create_user`]
* **RF07:** O sistema deve criar e salvar um usuário educacional. [Método: `create_educational_user`]
* **RF08:** O sistema deve criar e salvar um superusuário. [Método: `create_superuser`]
* **RF09:** O sistema deve gerar uma carteira para o usuário criado. [Método: `generate_wallet_to_user`]

### 3. Regras de Negócio (RN) e Validações
* **RN01:** A senha deve ter pelo menos 8 caracteres. [Método: `validatePassword`]
* **RN02:** A senha deve conter pelo menos 1 letra maiúscula. [Método: `validatePassword`]
* **RN03:** A senha deve conter pelo menos 1 caractere especial. [Método: `validatePassword`]
* **RN04:** O e-mail deve ser válido. [Método: `validate_email` da classe `UserCreateSerializer`]
* **RN05:** O usuário deve selecionar um perfil (Aluno ou Professor). [Método: `handleRegistrationStudent`]
* **RN06:** O sistema deve verificar se o email é válido antes de criar o usuário. [Método: `_create_user`]
* **RN07:** O sistema deve verificar se o tipo de usuário é válido antes de criar um usuário educacional. [Método: `create_educational_user`]
* **RN08:** O sistema deve criar uma Crest para o usuário educacional criado. [Método: `create_educational_user`]
* **RN09:** O sistema deve verificar se a instituição é válida antes de criar um superusuário. [Método: `create_superuser`]
* **RN10:** O sistema deve validar os dados de registro do usuário antes de criar o usuário. [Método: `_create_user`]
* **RN11:** O sistema deve criar uma carteira para o usuário registrado. [Método: `generate_wallet_to_user`]

### 4. Estrutura de Dados (Entradas/Saídas)
* **Principais Entradas:** Nome, sobrenome, e-mail, senha, confirmação de senha, instituição, perfil e outros campos de usuário.
* **Saídas/Efeitos Colaterais:** Criação de uma nova conta de usuário, envio de e-mail de boas-vindas, redirecionamento para a página de login, geração de carteira para o usuário criado e salvamento dos dados no banco de dados.