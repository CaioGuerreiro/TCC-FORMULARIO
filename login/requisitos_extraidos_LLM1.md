Aqui está o Documento de Requisitos Oficial consolidado, focado exclusivamente na funcionalidade de LOGIN:

---

### 1. Visão Geral

*   **Objetivo Principal:** O sistema Mangoo deve gerenciar o processo de autenticação de usuários (estudantes e professores), fornecendo uma interface de login para credenciais e um sistema robusto de autenticação e validação de tokens no backend. Ele deve controlar o acesso e o redirecionamento dos usuários com base no seu status de autenticação e tipo.
*   **Escopo do Documento:** Este documento detalha exclusivamente os requisitos funcionais, regras de negócio e estrutura de dados relacionados ao processo de login e autenticação de token.
*   **Dependências/Integrações Chave:**
    *   **Frontend (`login/page.tsx`):** `react`, `next/image`, `next/navigation`, `react-icons/fa`, `LoadingScreen`, `NavBar`, `InputSimple`, `Button`, `CarouselStudent`, `AlertModal`, `getApiUrl` (para comunicação com a API).
    *   **Backend (`token.py`, `views.py`):** `django.utils.translation`, `rest_framework.authentication.TokenAuthentication`, `rest_framework.exceptions.AuthenticationFailed`, `mangoo.users.token.ExpiringTokenAuthentication` (para lógica de token com expiração), `django.http`, `django.conf`, `django.views.defaults` (para tratamento de erros e views).

### 2. Requisitos Funcionais (RF)

*   **RF01:** O sistema deve exibir campos de entrada para e-mail (username) e senha na tela de login, permitindo ao usuário inserir os respectivos dados. [Componentes: `StudentLogin`, `InputSimple`; Métodos: `setEmail`, `setPassword`]
*   **RF02:** O sistema deve permitir ao usuário alternar a visibilidade da senha clicando nos ícones de olho (aberto/fechado). [Método: `setShowPassword`; Componentes: `FaEye`/`FaEyeSlash`]
*   **RF03:** O sistema deve iniciar o processo de login quando o usuário clicar no botão "Login" ou pressionar 'Enter' nos campos de e-mail ou senha. [Método: `handleLogin`; Componentes: `Button.Focused`, `InputSimple`]
*   **RF04:** O sistema deve enviar as credenciais (username e password) para a API de autenticação no backend. [Método: `handleLogin` (chamada `fetch` para `auth-token/`)]
*   **RF05:** O sistema deve armazenar o token de autenticação (`authToken`) e o tipo de usuário (`userType`) no `localStorage` após um login bem-sucedido. [Método: `handleLogin` (chamadas `localStorage.setItem`)]
*   **RF06:** O sistema deve redirecionar o usuário para a página '/student-home' se o tipo de usuário for 'S' (aluno) e para '/teacher-home' se for de outro tipo (professor) após um login bem-sucedido. [Método: `handleLogin` (chamada `router.push`)]
*   **RF07:** O sistema deve exibir uma tela de carregamento (`LoadingScreen`) durante as operações assíncronas, como o processo de login e redirecionamentos. [Estado: `isLoading` (render condicional de `LoadingScreen`)]
*   **RF08:** O sistema deve exibir um modal de alerta com uma mensagem de erro em caso de falha no login, permitindo ao usuário fechar o modal. [Método: `handleLogin` (chamadas `setAlertMessage`, `setAlertIsOpen`); Método: `onCloseAlertModal`]
*   **RF09:** O sistema de backend deve autenticar usuários com base em um token de autenticação fornecido. [Classe: `ExpiringTokenAuthentication`, Método: `authenticate_credentials`]
*   **RF10:** O sistema de backend deve atualizar a data de expiração de acesso do usuário após uma autenticação bem-sucedida via token. [Classe: `ExpiringTokenAuthentication`, Método: `authenticate_credentials` (chama `user.update_access_expires()`)]
*   **RF11:** O sistema de backend deve aplicar a autenticação baseada em token (com lógica de expiração) para proteger views que requerem acesso autenticado. [Função: `_authenticate_via_token`, Classe: `ExpiringTokenAuthentication`]
*   **RF12:** O sistema de backend deve permitir acesso a views protegidas somente se o usuário estiver autenticado (via sessão ou token) e ativo. [Decorador: `login_required_or_404` (bloco `if request.user.is_authenticated and request.user.is_active`)]

### 3. Regras de Negócio (RN) e Validações

*   **RN01:** O e-mail fornecido pelo usuário deve ser mapeado para o campo `username` e a senha para o campo `password` na requisição JSON de autenticação para a API. [Método: `handleLogin`]
*   **RN02:** Se a resposta da requisição de autenticação para a API não indicar sucesso (`response.ok` é `false`), o sistema deve tratar como um erro de login. [Método: `handleLogin`]
*   **RN03:** Em caso de falha no login (erro na requisição ou resposta não OK), o sistema deve limpar quaisquer tokens e tipos de usuário previamente armazenados no `localStorage`. [Método: `handleLogin`]
*   **RN04:** A tela de carregamento deve ser exibida por um período de 1 segundo antes de redirecionar para outras páginas (e.g., home). [Métodos: `handleBackToHome`, `handleForgotClick`, `handleRegisterClick` (uso de `setTimeout`)]
*   **RN05:** A requisição de autenticação para a API deve incluir o cabeçalho `Content-Type: application/json`. [Método: `handleLogin` (cabeçalho da requisição `fetch`)]
*   **RN06:** O campo "E-mail" na interface de login é um campo obrigatório. [Componente: `StudentLogin` (`<span className='asterisk'>*</span>`)]
*   **RN07:** O campo "Senha" na interface de login é um campo obrigatório. [Componente: `StudentLogin` (`<span className='asterisk'>*</span>`)]
*   **RN08:** A autenticação via token deve falhar se o acesso do usuário associado a esse token estiver expirado, lançando uma exceção `AuthenticationFailed` com a mensagem "Token expired. Please log in again.". [Classe: `ExpiringTokenAuthentication`]
*   **RN09:** Se um usuário não estiver autenticado (nem via sessão, nem via token) ou não estiver ativo, o acesso a views protegidas pelo decorador `login_required_or_404` deve ser negado e o sistema deve retornar uma resposta HTTP 404 ("Page not Found"). [Decorador: `login_required_or_404` (chamada `default_views.page_not_found`)]
*   **RN10:** A lógica de autenticação via token deve tratar exceções internas para garantir a robustez e evitar interrupções no fluxo de processamento de requisições, sem conceder acesso indevido. [Função: `_authenticate_via_token` (bloco `try...except Exception`)]

### 4. Estrutura de Dados (Entradas/Saídas)

*   **Principais Entradas:**
    *   `email` (string): Endereço de e-mail do usuário, capturado no campo de input do frontend. [Estado: `email` em `StudentLogin`]
    *   `password` (string): Senha do usuário, capturada no campo de input do frontend. [Estado: `password` em `StudentLogin`]
    *   `key` (string): O token de autenticação enviado nos cabeçalhos da requisição HTTP para o backend. [Método: `authenticate_credentials` em `ExpiringTokenAuthentication`]
    *   `request` (HttpRequest): Objeto de requisição HTTP do Django, contendo informações como cabeçalhos (para tokens) e status de usuário. [Função: `_authenticate_via_token`, Decorador: `login_required_or_404`]

*   **Saídas/Efeitos Colaterais:**
    *   **Frontend:**
        *   Requisição HTTP `POST` para `getApiUrl('auth-token/')` com `{ "username": email, "password": password }` no corpo da requisição JSON. [Método: `handleLogin`]
        *   Armazenamento de `authToken` (string) e `userType` (string) no `localStorage`. [Método: `handleLogin`]
        *   Redirecionamento do navegador para `/student-home` ou `/teacher-home`. [Método: `handleLogin` (via `router.push`)]
        *   Exibição de um modal de alerta (`AlertModal`) com mensagens de erro. [Método: `handleLogin`]
        *   Atualização do estado `isLoading` (boolean) para controle da tela de carregamento. [Método: `handleLogin`]
    *   **Backend:**
        *   Retorno de um objeto `User` e `Token` (tupla) em caso de autenticação bem-sucedida via token. [Método: `authenticate_credentials` em `ExpiringTokenAuthentication`]
        *   Lançamento de `AuthenticationFailed` em caso de token expirado ou inválido. [Método: `authenticate_credentials` em `ExpiringTokenAuthentication`]
        *   Modificação do objeto `request.user` para associar o usuário autenticado via token ou sessão. [Decorador: `login_required_or_404`]
        *   Retorno de `HttpResponseNotFound` (HTTP 404) para views protegidas se o usuário não estiver autenticado ou ativo. [Decorador: `login_required_or_404`]

---