### 1. Visão Geral
* **Objetivo Principal:** O objetivo principal deste sistema é fornecer uma plataforma para professores criarem, editarem e visualizarem missões personalizadas para seus alunos, integrando elementos de gameficação e gerenciamento de tarefas.
* **Dependências/Integrações:** As dependências incluem React, Next.js, Django, Django Rest Framework, bibliotecas de envio de e-mails, e componentes personalizados como `Input`, `Button`, `DifficultButton`, `FilesTypes`, `AlertModal`, `StudentTasks`, `FileView`, entre outras.

### 2. Requisitos Funcionais (RF)
* **RF01:** O sistema deve permitir que professores criem missões personalizadas com detalhes como nome, descrição, prazo de entrega, nível de dificuldade, e recompensas. [Método: `handleCreateMission` em `TeacherMission`]
* **RF02:** O sistema deve permitir que professores editem missões existentes, atualizando detalhes como nome, descrição, prazo de entrega, nível de dificuldade, e recompensas. [Método: `handleEditMission` em `TeacherMission`]
* **RF03:** O sistema deve exibir as missões criadas, mostrando detalhes como nome, descrição, prazo de entrega, nível de dificuldade, recompensas, e status. [Componente: `Page` em `teacher-mission-view`]
* **RF04:** O sistema deve permitir que alunos visualizem as missões disponíveis. [Método: `MissionsListStudent` em `StudentMission`]
* **RF05:** O sistema deve permitir que alunos enviem suas respostas para as missões. [Método: `UploadFile` em `StudentMissionView`]
* **RF06:** O sistema deve permitir que professores premiem alunos por completar missões. [Método: `handleAwardClick` em `TeacherMission`]
* **RF07:** O sistema deve notificar os usuários sobre missões que estão próximas do prazo de entrega. [Método: `notify_mission_deadline` tarefa]
* **RF08:** O sistema deve conceder experiência ao usuário quando ele completa uma missão. [Método: `gain_xp` função]
* **RF09:** O sistema deve permitir que professores visualizem as atividades entregues pelos alunos para uma missão específica. [Componente: `StudentTasks`]

### 3. Regras de Negócio (RN) e Validações
* **RN01:** O sistema deve verificar se o usuário está autenticado antes de permitir que ele acesse as missões. [Método: `fetchUserData` em `StudentMission` e `TeacherMission`]
* **RN02:** O sistema deve verificar se o usuário tem permissão para criar missões. [Método: `fetchClassroom` em `TeacherMission`]
* **RN03:** O sistema deve verificar se a missão está ativa antes de permitir que o aluno a envie. [Método: `fetchMission` em `StudentMissionView`]
* **RN04:** A data e hora de entrega de uma missão não podem ser no passado. [Método: `handleCreateMission` e `handleEditMission`]
* **RN05:** O sistema deve verificar se o token de autenticação é válido antes de permitir a criação, edição ou visualização de missões. [Métodos: `useEffect` em `TeacherMissionCreate` e `Page`]
* **RN06:** O sistema deve validar o tipo de usuário, apenas permitindo que professores acessem e manipulem missões. [Métodos: `useEffect` em `TeacherMissionCreate` e `Page`]
* **RN07:** Um trabalho de usuário não pode ser submetido para uma missão que já está concluída. [Método: `UserWorksCreateSerializer.validate`]
* **RN08:** Os tokens ganhos de um trabalho de usuário não podem exceder a recompensa em tokens da missão. [Método: `UserWorksUpdateSerializer.validate`]

### 4. Estrutura de Dados (Entradas/Saídas)
* **Principais Entradas:** 
 + Missão: nome, descrição, dificuldade, recompensa em tokens, data de vencimento, autor.
 + Trabalho de usuário: missão, comentário, arquivos anexados.
 + Item: nome, descrição, tipo, preço, imagem, turmas.
 + Badge: nome, critérios, imagem.
* **Saídas/Efeitos Colaterais:** 
 + Missão criada com sucesso.
 + Notificação de criação de missão enviada para os estudantes.
 + Trabalho de usuário criado ou atualizado com sucesso.
 + Notificação de avaliação de trabalho enviada para o usuário.
 + Item criado, lido, atualizado ou excluído com sucesso.
 + Badge criado, lido, atualizado ou excluído com sucesso.
 + Experiência concedida ao usuário.
 + Nível do usuário atualizado.