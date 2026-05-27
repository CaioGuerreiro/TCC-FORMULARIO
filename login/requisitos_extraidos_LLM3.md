### 1. Visão Geral
### 2. Requisitos Funcionais (RF)
### 3. Regras de Negócio (RN) e Validações
### 4. Estrutura de Dados (Entradas/Saídas)

#### 1. Visão Geral
O objetivo principal deste arquivo é controlar a autenticação de usuário para acesso à página do login.

#### 2. Requisitos Funcionais (RF)
*   **RF01: Autenticação do Usuário**
    *   O sistema deve autenticar o usuário antes de permitir a continuação do processo.
        +   [Método: `handleLogin`]
*   **RF02: Redirecionamento para Página de Login**
    *   Se o usuário não estiver autenticado, o sistema deve exibir uma mensagem de erro e redirecioná-lo para a página de login.
        +   [Método: `login_required_or_404` decorador]

#### 3. Regras de Negócio (RN) e Validações
*   **RN01: Verificação da E-mail do Usuário**
    *   Não é aplicável aqui, pois não há validação explícita de e-mail
*   **RN02: Falha na Autenticação com Senha Inválida**
    *   Se o usuário tentar fazer login com uma senha inválida, o sistema deve exibir uma mensagem de erro.
        +   [Método: `handleLogin`]
*   **RN03: Limpeza da Sessão do Usuário após Falho na Autenticação**
    *   [Método: `catch` block no `handleLogin`]

#### 4. Estrutura de Dados (Entradas/Saídas)
*   **Principais Entradas:** - e-mail do usuário - senha do usuário
*   **Saídas/Efeitos Colaterais:** - mensagem de erro em caso de falha na autenticação - redirecionamento para a página de login ou página de acesso restrito