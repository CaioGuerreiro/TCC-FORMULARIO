Como Engenheiro de Requisitos Sênior, compilei as anotações parciais em um Documento de Requisitos Oficial, focado exclusivamente na funcionalidade de **Registro de Usuários (REGISTER)**, conforme as diretrizes fornecidas.

---

### 1. Visão Geral

*   **Objetivo Principal:** O sistema Mangoo permite o registro de novos usuários (alunos, professores, usuários regulares e superusuários) através de uma interface de usuário dedicada e uma lógica de backend robusta. O processo envolve a coleta de dados do usuário via frontend, validação e persistência no backend, incluindo a criação de perfis específicos, carteiras e insígnias.

*   **Componentes Frontend Envolvidos (`page.tsx`):**
    *   `React`, `next/image`, `next/navigation` (router), `react-icons/fa` (ícones de senha).
    *   Utilitários: `getApiUrl` (para URLs da API).
    *   Componentes UI: `NavBar`, `InputSimple`, `Button`, `CarouselStudent`, `AlertModal`, `Dropdown`.

*   **Componentes Backend Envolvidos:**
    *   **API/Views (`views.py`):**
        *   `django.conf.settings`, `django.core.cache.cache`, `django.db.transaction`, `rest_framework` (status, authtoken, decorators, filters, generics, mixins, permissions, request, response, viewsets).
        *   Serializers: `mangoo.currency.api.serializers` (WalletSerializer), `mangoo.gamification.api.serializers` (CrestSerializer, CrestUpdateSerializer), `mangoo.users.api.serializers` (UserCreateSerializer, UserReadSerializer, UserSerializer, MyDataSerializer, UpdatePasswordSerializer).
        *   Modelos: `mangoo.users.models` (User).
        *   Permissões: `mangoo.users.permissions` (CanManageUserPermission, IsNotAuthenticated).
        *   Utils: `mangoo.utils.views` (CacheViewSetMixin, GetInstitutionViewSetMixin, MultiSerializerViewSetMixin).
    *   **Lógica Core de Usuários (`UserManager`):**
        *   `django.contrib.auth.hashers.make_password`, `django.contrib.auth.models.UserManager`, `django.utils.translation.gettext_lazy`.
        *   Modelos/Enums: `mangoo.gamification.models.Crest`, `mangoo.users.enums.UserTypeEnum`, `mangoo.institutions.models.Institution`.
        *   Serviços: `mangoo.currency.services.generate_wallet_to_user`.

### 2. Requisitos Funcionais (RF)

*   **RF01 - Interação do Usuário (Frontend):**
    *   **RF01.1:** O sistema deve permitir que o usuário insira nome, sobrenome, e-mail, senha, confirmação de senha, perfil (Aluno/Professor) e nome da instituição para registro. [Componente: StudentRegister]
    *   **RF01.2:** O sistema deve permitir ao usuário alternar a visibilidade dos campos de senha (mostrar/esconder). [Componente: InputSimple, Ícones: FaEye, FaEyeSlash]
    *   **RF01.3:** O sistema deve enviar os dados de registro (email, first\_name, institution, last\_name, password, password\_2, phone1, user\_type, phone2) para a API de usuários (`/users/`) utilizando o método POST. [Método: handleRegistrationStudent, Endpoint: `getApiUrl("users/")`]

*   **RF02 - Processamento de Registro (Backend - API View):**
    *   **RF02.1:** O sistema deve permitir o registro de um novo usuário somente se o usuário atual não estiver autenticado. [Classe: UsersViewSet, Método: get_permissions]
    *   **RF02.2:** O sistema de backend deve criar um novo registro de usuário no banco de dados com os dados fornecidos. [Classe: UsersViewSet, Método: create, utilizando `UserCreateSerializer`]
    *   **RF02.3:** O sistema de backend deve garantir a atomicidade da operação de criação de usuário. [Classe: UsersViewSet, Método: create]

*   **RF03 - Lógica de Criação de Usuário (Backend - UserManager):**
    *   **RF03.1:** O sistema deve normalizar o endereço de e-mail do usuário antes de sua criação e salvamento no banco de dados. [Método: `_create_user`]
    *   **RF03.2:** O sistema deve converter a senha fornecida para um formato hash antes de associá-la ao usuário e salvá-la. [Método: `_create_user`]
    *   **RF03.3:** O sistema deve associar o usuário a uma instituição específica, se uma instituição for fornecida durante o processo de criação. [Método: `_create_user`]
    *   **RF03.4:** O sistema deve invocar um serviço (`generate_wallet_to_user`) para gerar uma carteira associada a cada usuário recém-criado. [Método: `_create_user`]
    *   **RF03.5:** O sistema deve permitir a criação e salvamento de diferentes perfis de usuário:
        *   **RF03.5.1:** Usuário "regular", definindo `is_staff` e `is_superuser` como `False`. [Método: `create_user`]
        *   **RF03.5.2:** Usuário "educacional" (Aluno/Professor), exigindo nome, sobrenome e tipo de usuário específico. [Método: `create_educational_user`]
        *   **RF03.5.3:** Usuário "superuser", definindo `is_staff` e `is_superuser` como `True`. [Método: `create_superuser`]
    *   **RF03.6:** O sistema deve criar automaticamente uma insígnia (`Crest`) para cada usuário educacional recém-registrado. [Método: `create_educational_user`, `mangoo.gamification.models.Crest`]
    *   **RF03.7:** O sistema deve ser capaz de buscar um objeto `Institution` por seu Primary Key (PK) (string ou inteiro) ao criar um superusuário, caso o PK seja fornecido em vez do objeto completo. [Método: `create_superuser`]

*   **RF04 - Feedback e Redirecionamento (Frontend):**
    *   **RF04.1:** O sistema deve exibir uma mensagem de sucesso ao usuário após um registro bem-sucedido. [Método: handleRegistrationStudent, Componente: AlertModal]
    *   **RF04.2:** O sistema deve redirecionar o usuário para a página de login após um registro bem-sucedido. [Método: handleRegistrationStudent, Função: `router.push`]

### 3. Regras de Negócio (RN) e Validações

*   **RN01 - Validações de Entrada (Frontend):**
    *   **RN01.1:** Todos os campos obrigatórios (nome, sobrenome, e-mail, senha, confirmação de senha, nome da instituição) devem ser preenchidos para prosseguir com o registro. [Método: handleRegistrationStudent]
    *   **RN01.2:** O formato do e-mail inserido deve ser válido (regex: `^[^\s@]+@[^\s@]+\.[^\s@]+$`). [Método: handleRegistrationStudent]
    *   **RN01.3:** A senha deve ter no mínimo 8 caracteres, incluindo pelo menos 1 letra maiúscula e 1 caractere especial. [Função: validatePassword]
    *   **RN01.4:** As senhas inseridas nos campos 'Senha' e 'Confirmação de senha' devem ser idênticas. [Método: handleRegistrationStudent]
    *   **RN01.5:** Se qualquer validação de senha falhar, o botão "Criar conta" deve ser desabilitado. [Componente: Button.Focused, Propriedade: disabled]

*   **RN02 - Lógica de Atribuição de Dados (Frontend):**
    *   **RN02.1:** O tipo de usuário (`user_type`) é 'T' (Professor) se o perfil selecionado for "Professor", caso contrário é 'S' (Aluno). [Componente: StudentRegister, Variável: userType]
    *   **RN02.2:** Os números de telefone `phone1` e `phone2` são preenchidos com o valor padrão `"(xx)xxxxx-xxxx"` no momento do registro. [Método: handleRegistrationStudent, Variáveis: phone1, phone2]

*   **RN03 - Validações e Lógica de Processamento (Backend - API View):**
    *   **RN03.1:** O sistema de backend deve utilizar o `UserCreateSerializer` para validar e processar os dados de criação do usuário. [Classe: UsersViewSet, Variável: serializer_action_classes]
    *   **RN03.2:** O sistema de backend deve converter o e-mail do usuário para letras minúsculas antes de persistir os dados. [Classe: UsersViewSet, Método: create]

*   **RN04 - Validações e Lógica de Criação de Usuário (Backend - UserManager):**
    *   **RN04.1:** O campo `email` é mandatório para a criação de qualquer tipo de usuário. Se não for fornecido, o sistema deve lançar um `ValueError` com a mensagem "The Email field must be set". [Método: `_create_user`]
    *   **RN04.2:** O `user_type` para usuários educacionais deve ser estritamente `UserTypeEnum.STUDENT.value` ou `UserTypeEnum.TEACHER.value`. Se for inválido, o sistema deve lançar um `AssertionError` com a mensagem "Invalid user type.". [Método: `create_educational_user`]
    *   **RN04.3:** Ao criar um usuário regular, os campos `is_staff` e `is_superuser` são definidos como `False` por padrão. [Método: `create_user`]
    *   **RN04.4:** Ao criar um superusuário, os campos `is_staff` e `is_superuser` são definidos como `True` por padrão. [Método: `create_superuser`]
    *   **RN04.5:** A instituição é um campo obrigatório para a criação de um superusuário. Se não for fornecida, o sistema deve lançar um `ValueError` com a mensagem "The institution must be set for the superuser.". [Método: `create_superuser`]

*   **RN05 - Tratamento de Erros (Frontend):**
    *   **RN05.1:** Se a API retornar um status 400 durante o registro, o sistema deve exibir a mensagem "O usuário já existe ou a instituição é inválida". [Método: handleRegistrationStudent]
    *   **RN05.2:** Se a API retornar um erro diferente de 400 durante o registro, o sistema deve exibir a mensagem "Erro ao cadastrar novo usuário". [Método: handleRegistrationStudent]
    *   **RN05.3:** Em caso de erro na comunicação com a API (catch do `fetch`), o sistema deve exibir a mensagem "Erro ao salvar os dados. Tente novamente.". [Método: handleRegistrationStudent]

### 4. Estrutura de Dados (Entradas/Saídas)

*   **4.1. Entradas Principais:**
    *   **Do Frontend (via `handleRegistrationStudent` para a API):**
        *   `first_name` (string): Nome do usuário.
        *   `last_name` (string): Sobrenome do usuário.
        *   `email` (string): Endereço de e-mail do usuário.
        *   `password` (string): Senha escolhida pelo usuário.
        *   `password_2` (string): Confirmação da senha.
        *   `institution` (string): Nome da instituição do usuário.
        *   `selectedProfile` (string | null): Perfil selecionado pelo usuário ("Aluno" ou "Professor"), que determina `user_type`.
        *   `phone1` (string): Número de telefone 1 (preenchido com padrão `"(xx)xxxxx-xxxx"`).
        *   `phone2` (string): Número de telefone 2 (preenchido com padrão `"(xx)xxxxx-xxxx"`).
        *   `user_type` (string): Tipo de usuário ('S' para Aluno, 'T' para Professor).
    *   **Internas do Backend (`UserManager` - métodos de criação):**
        *   `email` (string): Endereço de e-mail do usuário (obrigatório).
        *   `password` (string): Senha (obrigatório para `_create_user`, `create_educational_user`; opcional para `create_user`, `create_superuser`).
        *   `first_name` (string): Nome do usuário (obrigatório para `create_educational_user`).
        *   `last_name` (string): Sobrenome do usuário (obrigatório para `create_educational_user`).
        *   `user_type` (string): Tipo de usuário ('STUDENT', 'TEACHER', 'REGULAR', 'SUPERUSER' - conforme contexto). (Obrigatório para `create_educational_user`).
        *   `institution`: Objeto `Institution`, string (PK da instituição), ou inteiro (PK da instituição). (Obrigatório para `create_superuser`, opcional/pode ser `None` para outros).
        *   `is_staff` (boolean): Indica se o usuário tem permissões de staff (padrão `False` para regular/educacional, `True` para superusuário).
        *   `is_superuser` (boolean): Indica se o usuário é superusuário (padrão `False` para regular/educacional, `True` para superusuário).
        *   `**extra_fields`: Argumentos de palavra-chave adicionais para o modelo `User`.

*   **4.2. Saídas/Efeitos Colaterais:**
    *   **No Frontend:**
        *   Exibição de mensagens de alerta (sucesso/erro) na interface do usuário. [Componente: AlertModal]
        *   Redirecionamento para a página de login. [Função: router.push]
    *   **No Backend (via API e UserManager):**
        *   Resposta HTTP 201 (Created) em caso de sucesso no registro via API.
        *   Criação de um novo registro de usuário na tabela `User` do banco de dados.
        *   Criação de um novo registro de carteira na tabela associada (via `generate_wallet_to_user`).
        *   Criação de um novo registro de insígnia (`Crest`) para usuários educacionais.
        *   Pode realizar uma consulta ao banco de dados para buscar um objeto `Institution` se o PK for fornecido.
        *   Retorno de um objeto de modelo `User` recém-criado e salvo no banco de dados pelos métodos do `UserManager`.
        *   Lançamento de `ValueError` ou `AssertionError` em caso de falha nas validações de backend.