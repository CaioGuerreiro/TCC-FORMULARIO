Como Engenheiro de Requisitos Sênior, compilei as anotações parciais em um Documento de Requisitos Oficial, focado nas funcionalidades de MISSÕES e GAMEFICAÇÃO.

---

### 1. Visão Geral

Este documento detalha os requisitos para o sistema de gerenciamento de missões e gamificação, que atende tanto alunos quanto professores. O objetivo principal é fornecer uma plataforma robusta para:
*   **Alunos:** Visualizar missões, acessar materiais de apoio, submeter trabalhos e acompanhar o status de suas submissões e recompensas.
*   **Professores:** Criar, editar e gerenciar missões em turmas específicas, definir recompensas, anexar materiais, revisar submissões de alunos e premiá-los com tokens.

**Dependências e Integrações Chave:**
*   **Frameworks:** Next.js (roteamento, componentes), React (Hooks de estado e efeito).
*   **Bibliotecas:** `react-icons/fa`.
*   **APIs e Serviços:** Utilidades de API (`getApiUrl`, `API_BASE_URL`) para comunicação com o backend.
*   **Armazenamento Local:** `localStorage` (para tokens de autenticação e tipo de usuário), `sessionStorage` (para controle de recarga de página).
*   **Componentes de UI Customizados:**
    *   **Navegação e Layout:** `NavBar`, `SidebarStudent`, `SidebarTeacher`, `Button`.
    *   **Missões e Conteúdo:** `MissionsListStudent`, `MissionsListTeacher`, `StudentMissionView`, `MissionResults`, `FileView`, `UploadFile`, `FilesTypes`, `StudentTasks`, `InfoIcon`.
    *   **Interação e Feedback:** `Input`, `InputSimple`, `DifficultButton`, `Award`, `AlertModal`, `Image`.
    *   **Outros:** `StudentProfiles` (para visualização de perfis por professores).

---

### 2. Requisitos Funcionais (RF)

1.  **RF001 - Gerenciamento de Missões (Professor):**
    *   **RF001.1:** O sistema deve permitir ao professor criar novas missões, definindo título, descrição, prazo de entrega (data e hora), nível de dificuldade, tags/disciplinas e quantidade de tokens de recompensa. [Classes: `teacher-mission-create/page.tsx`]
    *   **RF001.2:** O sistema deve permitir ao professor anexar e gerenciar (visualizar/remover) múltiplos arquivos aos materiais de uma missão durante a criação e edição. [Classes: `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`, Componente: `FilesTypes`]
    *   **RF001.3:** O sistema deve permitir ao professor editar missões existentes, atualizando seus detalhes e gerenciando arquivos anexados. [Classes: `teacher-mission-edit/[id]/page.tsx`]
    *   **RF001.4:** O sistema deve exibir ao professor uma lista das missões criadas por ele para uma turma específica. [Classe: `TeacherMission`, Componente: `MissionsListTeacher`]

2.  **RF002 - Visualização de Missões (Professor e Aluno):**
    *   **RF002.1:** O sistema deve permitir ao aluno visualizar uma lista de missões disponíveis (em aberto e finalizadas) para sua turma, com a opção de alternar entre as categorias. [Classe: `StudentMission`, Componente: `MissionsListStudent`]
    *   **RF002.2:** O sistema deve exibir os detalhes completos de uma missão específica, incluindo nome, descrição, autor, prazo de entrega, valor de recompensa em tokens, nível de dificuldade e status atual, tanto para alunos quanto para professores. [Classes: `StudentMissionView`, `teacher-mission-view/[code]/[id]/page.tsx`]
    *   **RF002.3:** O sistema deve exibir os materiais de aprendizagem (arquivos) associados a uma missão, diferenciando visualmente imagens de outros tipos de arquivo, para ambos os perfis (aluno/professor). [Classes: `StudentMissionView`, `teacher-mission-view/[code]/[id]/page.tsx`]
    *   **RF002.4:** O sistema deve permitir a abertura de arquivos anexados (sejam materiais ou submissões) em uma nova janela/aba. [Componente: `FileView`, Métodos: `handleFileClick`]

3.  **RF003 - Submissão e Avaliação de Missões:**
    *   **RF003.1:** O sistema deve possibilitar que o aluno faça o upload de arquivos como submissão para uma missão, desde que ainda não a tenha enviado. [Classe: `StudentMissionView`, Componente: `UploadFile`]
    *   **RF003.2:** O sistema deve exibir os resultados da submissão de uma missão para o aluno, caso a missão já tenha sido enviada. [Classe: `StudentMissionView`, Componente: `MissionResults`]
    *   **RF003.3:** O sistema deve listar as atividades entregues pelos alunos para uma missão específica, permitindo ao professor revisá-las. [Classe: `teacher-mission-view/[code]/[id]/page.tsx`, Componente: `StudentTasks`]

4.  **RF004 - Gamificação e Recompensas:**
    *   **RF004.1:** O sistema deve exibir claramente o valor em tokens (recompensa) e o nível de dificuldade (Fácil, Médio, Difícil) de cada missão nas telas de visualização, criação e edição. [Classes: `StudentMissionView`, `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`, `teacher-mission-view/[code]/[id]/page.tsx`]
    *   **RF004.2:** O sistema deve permitir ao professor iniciar o processo de premiação de um aluno com tokens. [Classe: `TeacherMission`, Componente: `Award`]
    *   **RF004.3:** O sistema deve permitir ao professor visualizar os perfis dos alunos de uma turma. [Classe: `TeacherMission`, Componente: `StudentProfiles`]

5.  **RF005 - Navegação e Feedback ao Usuário:**
    *   **RF005.1:** O sistema deve exibir mensagens de alerta (sucesso ou erro) para feedback ao usuário após ações críticas como criação ou edição de missão. [Componente: `AlertModal`]
    *   **RF005.2:** O sistema deve permitir o retorno à página anterior através de elementos de interface dedicados (ex: botões "Retornar", "Cancelar"). [Métodos: `router.back()`]
    *   **RF005.3:** O sistema deve garantir a exibição correta e persistência dos dados de missão ao navegar ou recarregar a página, controlando o histórico de navegação. [Classe: `teacher-mission-view/[code]/[id]/page.tsx`, `sessionStorage` (para recarga)]

---

### 3. Regras de Negócio (RN) e Validações

1.  **RN001 - Autenticação e Autorização:**
    *   **RN001.1:** O acesso a qualquer funcionalidade de missão ou gamificação requer um token de autenticação válido. [Classes: `StudentMissionView`, `TeacherMission`, `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`, `teacher-mission-view/[code]/[id]/page.tsx`]
    *   **RN001.2:** Apenas usuários com perfil de 'T' (Professor) têm permissão para criar, editar, gerenciar e visualizar missões para professores, bem como iniciar a premiação de tokens. Tentativas de acesso não autorizado devem ser impedidas ou redirecionadas. [Classes: `TeacherMission`, `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`, `teacher-mission-view/[code]/[id]/page.tsx`]

2.  **RN002 - Regras de Missão (Professor):**
    *   **RN002.1:** A criação e edição de missões, bem como a premiação de alunos, estão vinculados a uma turma específica. [Classes: `TeacherMission`, `teacher-mission-create/page.tsx`]
    *   **RN002.2:** Uma missão inativa (`isActive === false`) não pode ser editada. [Classe: `teacher-mission-edit/[id]/page.tsx`]
    *   **RN002.3:** Os seguintes campos são obrigatórios para a criação e edição de uma missão: Título da Missão, Descrição da Atividade, Prazo de Entrega (data e hora) e Disciplina/Tag. [Classes: `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`]
    *   **RN002.4:** O prazo de entrega de uma missão não pode ser definido para o passado. [Classe: `teacher-mission-create/page.tsx`]
    *   **RN002.5:** A dificuldade de uma missão é padronizada como "Fácil" (E) ao iniciar o processo de criação, mas pode ser alterada. [Classe: `teacher-mission-create/page.tsx`]
    *   **RN002.6:** O valor de recompensa em tokens deve ser um número inteiro. [Classes: `teacher-mission-create/page.tsx`, `teacher-mission-edit/[id]/page.tsx`]

3.  **RN003 - Submissão de Missões (Aluno):**
    *   **RN003.1:** Um aluno só pode submeter arquivos para uma missão uma única vez. Após a submissão, a interface de upload deve ser substituída pela visualização dos resultados. [Classe: `StudentMissionView`, variável de estado: `wasSend`]

4.  **RN004 - Apresentação de Dados:**
    *   **RN004.1:** A dificuldade da missão (E, M, H) deve ser traduzida para as labels "Fácil", "Médio" e "Difícil" para exibição ao usuário. [Função: `getDifficultyLabel`]
    *   **RN004.2:** O status da missão (A, G) deve ser traduzido para as labels "Ativa", "Em Correção" ou "Encerrado" para exibição ao usuário. [Classes: `StudentMissionView`, `teacher-mission-view/[code]/[id]/page.tsx`]
    *   **RN004.3:** A data e hora limite de uma missão (`dead_line`) devem ser exibidas sem ajuste de fuso horário local. [Função: `formatDateTime`]
    *   **RN004.4:** URLs de arquivos anexados que não começam com `http` ou `https` devem ser consideradas relativas à API base (`https://api.mangoo.app.br`) para formar a URL completa. [Classes: `teacher-mission-view/[code]/[id]/page.tsx`]

---

### 4. Estrutura de Dados (Entradas/Saídas)

*   **Principais Entradas:**
    *   **Identificadores de Navegação (URL Params):**
        *   `id` (string): ID único da missão (para visualização de aluno, edição e visualização de professor). [Método: `useParams`]
        *   `classroomCode` (string): Código da turma (para gerenciamento de missões de professor, criação e visualização). [Método: `useParams`, `useSearchParams`]
        *   `classroomId` (string): ID da turma (para listagem de missões de aluno).
    *   **Dados de Autenticação e Usuário (localStorage):**
        *   `localStorage.authToken` (string): Token de autenticação do usuário, necessário para todas as requisições autenticadas.
        *   `localStorage.userType` (string): Tipo de usuário ('S' para Aluno, 'T' para Professor), usado para controle de acesso.
    *   **Dados de Formulário (Criação/Edição de Missão):**
        *   `name` (string): Título da missão.
        *   `description` (string): Descrição detalhada da atividade.
        *   `dead_line` (string): Prazo de entrega (formato "YYYY-MM-DD HH:MM").
        *   `difficulty` (string): Nível de dificuldade ("E", "M", "H").
        *   `tag` (string): Tag/disciplina associada à missão (na criação) ou `classroom_name` (na edição, para referência da turma).
        *   `reward_tokens` (number): Quantidade de tokens de recompensa.
        *   `files` (File[]): Lista de arquivos para anexar (enviados como `FormData`).
    *   **Dados de Submissão (Aluno):**
        *   `files` (File[]): Arquivos enviados pelo aluno como resposta à missão (via `UploadFile`).
    *   **Dados do Formulário de Premiação (Professor):**
        *   Dados do formulário de premiação enviados ao componente `Award`.

*   **Saídas/Efeitos Colaterais:**
    *   **Requisições API (GET, POST, PATCH):**
        *   `GET getApiUrl("missions/{id}")`: Busca detalhes de uma missão.
        *   `GET getApiUrl("user-works/?mission={id}")`: Verifica status de submissão do aluno.
        *   `GET getApiUrl("my-data/")`: Obtém dados do usuário logado (incluindo ID do aluno).
        *   `GET getApiUrl("classrooms/{classroomId}/")` ou `getApiUrl("classrooms/{classroomCode}/")`: Obtém dados de uma turma.
        *   `POST getApiUrl("missions/")`: Cria uma nova missão.
        *   `PATCH getApiUrl("missions/{id}")`: Atualiza uma missão existente.
        *   `POST getApiUrl("user-works/")`: Envia a submissão do aluno para uma missão.
    *   **Atualização da Interface do Usuário:**
        *   Exibição dos detalhes da missão (título, descrição, prazo, recompensas, dificuldade, status).
        *   Exibição de listas de missões (ativas/finalizadas para aluno, criadas para professor).
        *   Exibição de materiais de aprendizagem e arquivos anexados (imagens, documentos).
        *   Exibição de formulário de upload de arquivos ou resultados de submissão.
        *   Exibição de mensagens de alerta (sucesso/erro) via `AlertModal`.
        *   Renderização de componentes de gerenciamento (ex: `StudentTasks` para atividades entregues).
        *   Abertura de modais (`Award`, `AlertModal`).
    *   **Navegação e Redirecionamento:**
        *   Redirecionamento para páginas anteriores (`router.back()`).
        *   Navegação para páginas de criação de missão (`/teacher-mission-create`), mural da turma (`/teacher-mural`), lista de turmas (`/teacher-classrooms`).
    *   **Armazenamento Local/Sessão:**
        *   Modificações em `sessionStorage` para controle de recarga da página.
        *   Cópia do código da turma para a área de transferência (`navigator.clipboard.writeText`).
    *   **Dados Retornados da API:**
        *   Objetos `Mission` com seus atributos (id, name, description, deadline, difficulty, reward_tokens, status, etc.).
        *   Listas de `Mission` (para aluno e professor).
        *   Objetos `User` e `Classroom` com seus dados.
        *   Listas de `StudentTask` (submissões de alunos).