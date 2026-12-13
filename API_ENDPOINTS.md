# API Endpoints Documentation

## 📡 Base URL

```
http://localhost:3000
```

## ✅ Health Check

```http
GET /health
```

**Response:**
```json
{
  "status": "OK",
  "message": "ClickUp API is running",
  "timestamp": "2024-01-01T12:00:00.000Z",
  "port": 3000
}
```

---

## 👥 Usuários / Users

```http
GET    /users              - Listar todos os utilizadores
GET    /users/:id          - Obter utilizador por ID
POST   /users              - Criar novo utilizador
PUT    /users/:id          - Atualizar utilizador
DELETE /users/:id          - Deletar utilizador
```

---

## 📋 Projetos / Projects

```http
GET    /projects           - Listar todos os projetos
GET    /projects/:id       - Obter projeto por ID
POST   /projects           - Criar novo projeto
PUT    /projects/:id       - Atualizar projeto
DELETE /projects/:id       - Deletar projeto
```

---

## ✅ Tarefas / Tasks

```http
GET    /tasks              - Listar todas as tarefas
GET    /tasks/:id          - Obter tarefa por ID
POST   /tasks              - Criar nova tarefa
PUT    /tasks/:id          - Atualizar tarefa
DELETE /tasks/:id          - Deletar tarefa
```

---

## 🏷️ Tags

```http
GET    /tags               - Listar todas as tags
GET    /tags/:id           - Obter tag por ID
POST   /tags               - Criar nova tag
PUT    /tags/:id           - Atualizar tag
DELETE /tags/:id           - Deletar tag
```

---

## 🔔 Notificações / Notifications

```http
GET    /notifications      - Listar notificações
GET    /notifications/:id  - Obter notificação por ID
POST   /notifications      - Criar notificação
DELETE /notifications/:id  - Deletar notificação
```

---

## 🏃 Sprints

```http
GET    /sprints            - Listar sprints
GET    /sprints/:id        - Obter sprint por ID
POST   /sprints            - Criar sprint
PUT    /sprints/:id        - Atualizar sprint
DELETE /sprints/:id        - Deletar sprint
```

---

## 📊 Status / Statuses

```http
GET    /project_status     - Listar status de projetos
GET    /task_status        - Listar status de tarefas
GET    /task_status_history - Histórico de status de tarefas
```

---

## 🏷️ Categorias / Categories

```http
GET    /categories         - Listar categorias
GET    /categories/:id     - Obter categoria
POST   /categories         - Criar categoria
PUT    /categories/:id     - Atualizar categoria
DELETE /categories/:id     - Deletar categoria
```

---

## 📌 Tipos de Tarefas / Task Types

```http
GET    /task_types         - Listar tipos de tarefas
GET    /task_types/:id     - Obter tipo de tarefa
POST   /task_types         - Criar tipo de tarefa
PUT    /task_types/:id     - Atualizar tipo de tarefa
DELETE /task_types/:id     - Deletar tipo de tarefa
```

---

## 🎯 Prioridades / Priorities

```http
GET    /priorities         - Listar prioridades
GET    /priorities/:id     - Obter prioridade
POST   /priorities         - Criar prioridade
PUT    /priorities/:id     - Atualizar prioridade
DELETE /priorities/:id     - Deletar prioridade
```

---

## 👥 Equipas / Teams

```http
GET    /teams              - Listar equipas
GET    /teams/:id          - Obter equipa
POST   /teams              - Criar equipa
PUT    /teams/:id          - Atualizar equipa
DELETE /teams/:id          - Deletar equipa
```

---

## 👤 Atribuições / Assignees

```http
GET    /task_assignees     - Listar atribuições
POST   /task_assignees     - Criar atribuição
DELETE /task_assignees/:id - Remover atribuição
```

---

## 📎 Anexos / Attachments

```http
GET    /task_attachments   - Listar anexos
GET    /task_attachments/:id - Obter anexo
POST   /task_attachments   - Fazer upload de anexo
DELETE /task_attachments/:id - Deletar anexo
```

---

## ⭐ Votos / Votes

```http
GET    /task_votes         - Listar votos
POST   /task_votes         - Criar voto
DELETE /task_votes/:id     - Deletar voto
```

---

## 🔗 Dependências / Dependencies

```http
GET    /task_dependencies  - Listar dependências
POST   /task_dependencies  - Criar dependência
DELETE /task_dependencies/:id - Deletar dependência
```

---

## ❤️ Favoritos / Favorites

```http
GET    /favorite_tasks     - Listar favoritos
POST   /favorite_tasks     - Adicionar favorito
DELETE /favorite_tasks/:id - Remover favorito
```

---

## ⏰ Lembretes / Reminders

```http
GET    /reminders          - Listar lembretes
POST   /reminders          - Criar lembrete
DELETE /reminders/:id      - Deletar lembrete
```

---

## 💬 Menções / Mentions

```http
GET    /mentions           - Listar menções
POST   /mentions           - Criar menção
DELETE /mentions/:id       - Deletar menção
```

---

## ⏱️ Registos de Tempo / Time Logs

```http
GET    /time_logs          - Listar registos de tempo
POST   /time_logs          - Criar registo de tempo
PUT    /time_logs/:id      - Atualizar registo de tempo
DELETE /time_logs/:id      - Deletar registo de tempo
```

---

## 📈 Estatísticas / Statistics

```http
GET    /statistics/ranking - Obter ranking de utilizadores
```

---

## 🔐 Permissões / Permissions

```http
GET    /project_permissions - Listar permissões
POST   /project_permissions - Criar permissão
DELETE /project_permissions/:id - Deletar permissão
```

---

## 📝 Notas de Uso

### Exemplo de Requisição GET

```typescript
import { apiGet } from './api';

const users = await apiGet<User[]>('/users');
```

### Exemplo de Requisição POST

```typescript
import { apiPost } from './api';

const newUser = await apiPost<User>('/users', {
  name: 'João',
  email: 'joao@example.com',
});
```

### Exemplo com Parâmetros de Query

```typescript
const users = await apiGet<User[]>('/users?sort=name&search=João');
```

---

## 🚀 Health Check

Use o endpoint `/health` para verificar se o backend está disponível:

```typescript
import { checkBackendHealth } from './healthCheck';

const health = await checkBackendHealth();
if (health.status === 'OK') {
  console.log('Backend está disponível');
}
```

---

## 📚 Endpoints por Categorias

### 🔷 Gestão de Projeto
- Projects
- Project Status
- Project Permissions

### 🔶 Gestão de Tarefas
- Tasks
- Task Status
- Task Types
- Task Status History
- Task Assignees
- Task Attachments
- Task Votes
- Task Dependencies

### 🔵 Organização
- Tags
- Categories
- Priorities

### 🟢 Utilizadores & Equipas
- Users
- Teams
- Team Members Roles

### 🟡 Comunicação
- Notifications
- Mentions
- Comments

### 🟣 Gestão de Tempo
- Sprints
- Time Logs
- Reminders

### 📊 Dados
- Statistics
- Favorite Tasks
