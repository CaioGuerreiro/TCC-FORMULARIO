### 1. Visão Geral
* **Objetivo Principal:** O sistema de login é projetado para autenticar usuários e direcioná-los para páginas específicas com base em seu tipo de usuário (aluno ou professor).
* **Dependências/Integrações:** O sistema utiliza React, Next.js, Django, Django Rest Framework, e bibliotecas como `react-icons` e `mimetypes`.

### 2. Requisitos Funcionais (RF)
* **RF01:** O sistema deve validar a autenticação do usuário antes de processar a requisição. [Método: `handleLogin` em `login/page.tsx`]
* **RF02:** O sistema deve redirecionar o usuário para a página de login após um período de inatividade. [Método: `ExpiringTokenAuthentication` em `token.py`]
* **RF03:** O sistema deve permitir que o usuário esqueça sua senha e redirecione para a página de recuperação de senha. [Método: `handleForgotClick` em `login/page.tsx`]
* **RF04:** O sistema deve permitir que o usuário se registre e redirecione para a página de cadastro. [Método: `handleRegisterClick` em `login/page.tsx`]

### 3. Regras de Negócio (RN) e Validações
* **RN01:** Se o token de autenticação expirar, o sistema deve lançar uma exceção de autenticação falha. [Método: `ExpiringTokenAuthentication` em `token.py`]
* **RN02:** Se o usuário não estiver autenticado, o sistema deve retornar uma página de erro 404. [Método: `login_required_or_404` em `views.py`]
* **RN03:** Se o usuário não for staff ou admin, o sistema deve retornar uma página de erro 404. [Método: `staff_member_required_or_404` em `views.py`]

### 4. Estrutura de Dados (Entradas/Saídas)
* **Principais Entradas:** 
 + Email do usuário
 + Senha do usuário
* **Saídas/Efeitos Colaterais:** 
 + Token de autenticação
 + Redirecionamento para a página de login ou de recuperação de senha
 + Armazenamento do token de autenticação no local storage

Remoção de seções desnecessárias e consolidação de informações para atender às diretrizes fornecidas.