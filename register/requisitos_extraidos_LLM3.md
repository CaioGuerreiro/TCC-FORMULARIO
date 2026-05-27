### 1. Visão Geral
* **Objetivo Principal:** Este arquivo é responsável por gerenciar as informações de usuário, incluindo a criação e edição de usuários.
* **Dependências/Integrações:** - `django.contrib.auth.hashers`: Utilizado para hashing senhas - `django.contrib.auth.models`: Utilizado para definir o modelo de usuário - `mangoo.gamification.models`: Utilizado para criar um objeto `Crest` associado ao usuário educacional - `mangoo.users.enums`: Utilizado para definir a enumeração de tipos de usuário

### 2. Requisitos Funcionais (RF)
* **RF01:** O sistema deve criar e salvar um novo superusuário.
* **RF02:** O sistema deve verificar se o campo `email` do usuário não está vazio antes de salva-lo.

### 3. Regras de Negócio (RN) e Validações
* **RN01:** Antes de criar um novo usuário, o sistema deve verificar se o tipo de usuário é válido.
* **RN02:** Ao criar um novo usuário regular, o sistema deve garantir que o campo `is_staff` esteja no valor falso por padrão.

### 4. Estrutura de Dados (Entradas/Saídas)
* **Principais Entradas:**
 + Email do usuário
 + Senha do usuário
 + Tipo de usuário (educacional ou regular)
* **Saídas/Efeitos Colaterais:** 
 + O usuário criado com sucesso

### 5. Extraia apenas requisitos relacionados a REGISTER
**RN03:** O sistema deve criar e associar um objeto `Crest` ao novo usuário educacional criado.
**RF04:** O sistema deve verificar se o campo `email` do usuário não está vazio antes de salva-lo.