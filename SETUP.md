# 🚀 Setup Completo do Projeto M5_Mini_Projeto

## 📋 Estrutura do Projeto

```
M5_Mini_Projeto/
├── DB/backend/              # Backend Node.js com Express
├── TS/frontend/             # Frontend TypeScript (vanilla)
├── REACT/clickUp/           # Frontend React com TypeScript
└── README.md
```

## ⚙️ Configuração do Backend

### 1. Dependências
O backend já possui todas as dependências configuradas em `DB/backend/package.json`:
- Express
- CORS
- MySQL2
- Dotenv

### 2. Arquivo de Ambiente
O arquivo `.env` já está configurado em `DB/backend/src/.env` com:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=clickup_db
DB_PORT=3306
PORT=3000
NODE_ENV=development
```

### 3. Inicializar o Backend
```bash
cd DB/backend
npm install  # Se necessário
npm start    # Inicia com nodemon (auto-reload)
```

O backend estará disponível em **http://localhost:3000**

---

## ⚙️ Configuração do Frontend TypeScript (TS)

### 1. Arquivo de Ambiente
Já configurado em `TS/frontend/.env` e `TS/frontend/.env.local`:
```
VITE_API_BASE_URL=http://localhost:3000
VITE_API_TIMEOUT=30000
```

### 2. Usar a Configuração
O arquivo [TS/frontend/src/api/config.ts](TS/frontend/src/api/config.ts) está configurado para usar:
```typescript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'http://localhost:3000';
```

### 3. Arquivos de Importação
- **Constants**: [TS/frontend/src/api/utils/constants.ts](TS/frontend/src/api/utils/constants.ts)
- **Config**: [TS/frontend/src/api/config.ts](TS/frontend/src/api/config.ts)

### 4. Inicializar o Frontend TS
```bash
cd TS/frontend
npm install  # Se necessário
npm build    # Build para produção
npm watch    # Watch mode para desenvolvimento
```

---

## ⚙️ Configuração do Frontend React (ClickUp)

### 1. Arquivo de Ambiente
Já configurado em `REACT/clickUp/.env` e `REACT/clickUp/.env.local`:
```
VITE_API_BASE_URL=http://localhost:3000
VITE_API_TIMEOUT=30000
```

### 2. API Client
Arquivo [REACT/clickUp/src/api.ts](REACT/clickUp/src/api.ts) com funções prontas:
```typescript
import { apiGet, apiPost, apiPut, apiDelete } from './api';

// Uso:
const users = await apiGet<User[]>('/users');
```

### 3. Inicializar o Frontend React
```bash
cd REACT/clickUp
npm install  # Se necessário
npm run dev  # Dev server Vite
# ou
npm run build  # Build para produção
```

O frontend estará disponível em **http://localhost:5173** (porta padrão do Vite)

---

## 🔄 Como Executar Tudo (Terminal Único)

```bash
# Terminal 1: Backend
cd DB/backend
npm start

# Terminal 2: Frontend TS
cd TS/frontend
npm watch

# Terminal 3: Frontend React
cd REACT/clickUp
npm run dev
```

## 📡 URLs Disponíveis

| Serviço | URL | Status |
|---------|-----|--------|
| Backend | http://localhost:3000 | ✅ Configurado |
| TS Frontend | http://localhost (localhost:3000) | ✅ Configurado |
| React Frontend | http://localhost:5173 | ✅ Configurado |
| Database | localhost:3306 | ✅ Configurado |

---

## 🔗 Endpoints do Backend

Todos os frontends acessam os seguintes endpoints:

### Exemplos de Endpoints
- `GET /users` - Lista de usuários
- `GET /projects` - Lista de projetos
- `GET /tasks` - Lista de tarefas
- `GET /teams` - Lista de equipes
- `GET /statistics` - Estatísticas

Ver [DB/backend/src/routes](DB/backend/src/routes) para documentação completa.

---

## 🧪 Testar Conexão

### Via TS Frontend
```bash
cd TS/frontend
npm run test
```

### Via React Frontend (quando adicionado)
```bash
cd REACT/clickUp
npm run dev
```

---

## 📝 Notas Importantes

1. **Porta do Backend**: `3000` (configurável em `.env`)
2. **CORS**: Habilitado para todos os origins (`*`)
3. **Timeout da API**: 30 segundos (configurável em `.env`)
4. **Database**: MySQL já deve estar rodando na porta `3306`

---

## 🆘 Troubleshooting

### Erro: "ECONNREFUSED localhost:3000"
- Backend não está rodando
- Execute `npm start` em `DB/backend`

### Erro: "API Request Timeout"
- Aumentar `VITE_API_TIMEOUT` em `.env`
- Verificar se o backend está respondendo

### Erro: "Database Connection Failed"
- Verificar credenciais em `DB/backend/src/.env`
- Verificar se MySQL está rodando

---

## 📚 Referências

- [Backend Express App](DB/backend/src/app.js)
- [TS API Config](TS/frontend/src/api/config.ts)
- [React API Config](REACT/clickUp/src/api.ts)
- [Environment Setup](DB/backend/src/.env)
