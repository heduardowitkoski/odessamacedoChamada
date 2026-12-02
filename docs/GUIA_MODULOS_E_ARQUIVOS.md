# Guia de Módulos e Arquivos

Este guia descreve **o que cada pasta e arquivo faz**, como os módulos se conectam e onde mexer para cada tipo de alteração. Leia antes o [`README.md`](../README.md).

---

## 1. Estrutura da raiz

```
odessamacedoChamada/
├── backend/                  API NestJS (regras de negócio, e-mail, Supabase)
├── frontend/                 SPA React (todas as telas)
├── figma/                    Protótipo de design original (NÃO usado em produção)
├── docs/                     Esta documentação
├── .github/workflows/        Backup automático diário do banco
├── README.md                 Visão geral e onboarding
├── DOCUMENTACAO_PROJETO.md   Histórico de requisitos/funcionalidades entregues
├── DIAGRAMAS_UML.md          Diagramas de casos de uso, classes e sequência
├── COMO_FUNCIONA_O_BACKUP.txt Explicação do backup
├── projeto-odessa-macedo.docx Documento acadêmico do projeto extensionista
└── package.json              Scripts auxiliares da raiz
```

---

## 2. Backend (`backend/`)

### 2.1 Arquitetura

NestJS organizado em **módulos por domínio**. Cada módulo tem `*.module.ts` (registro), `*.controller.ts` (rotas HTTP) e `*.service.ts` (regras). Arquivos `*.spec.ts` são testes Jest.

```mermaid
flowchart TD
  App["AppModule"] --> Sup["SupabaseModule"]
  App --> DB["DatabaseModule (cache em RAM + sync)"]
  App --> Email["EmailModule"]
  App --> Alunos["AlunosModule"]
  App --> Turmas["TurmasModule"]
  App --> Freq["FrequenciasModule"]
  App --> Admin["AdminModule"]
  App --> Mural["MuralModule"]
  App --> Rel["RelatoriosModule"]
  Alunos --> DB
  Alunos --> Email
  Freq --> DB
  Freq --> Email
  Turmas --> DB
  Admin --> DB
  Admin --> Sup
  Mural --> Sup
  Rel --> DB
  DB --> Sup
```

### 2.2 Arquivos de configuração

| Arquivo | Função |
|---|---|
| `package.json` | Dependências e scripts (`start:dev`, `build`, `test`) |
| `nest-cli.json`, `tsconfig*.json` | Configuração do compilador Nest/TypeScript |
| `eslint.config.mjs`, `.prettierrc` | Lint e formatação |
| `test/app.e2e-spec.ts`, `test/jest-e2e.json` | Teste ponta a ponta básico |
| `*.sql` | Scripts de criação/migração/seed do banco (ver README §5) |

### 2.3 Núcleo

| Arquivo | Responsabilidade |
|---|---|
| `src/main.ts` | Inicializa o Nest, habilita CORS e sobe na porta `PORT` (3000) |
| `src/app.module.ts` | Importa todos os módulos e o `ConfigModule` (lê `.env`) |
| `src/app.controller.ts` / `app.service.ts` | `GET /` — health check |

### 2.4 Módulos de infraestrutura

#### `supabase/`
- **`supabase.service.ts`** — cria o cliente Supabase com a *service role key* e o expõe via `getClient()`. Usado para tabelas e para `auth.admin` (criar usuários, gerar links). ⚠️ contém fallback de chave embutido — remover.

#### `database/`
- **`database.service.ts`** — **coração do backend**. Mantém em memória (`memoryDb`) `alunos`, `turmas`, `frequencias`, `lista_espera` e `logs`; carrega do Supabase na inicialização e grava de volta de forma assíncrona. Métodos principais:
  - `getAlunos()`, `createAluno()`, `updateAluno()`, `updateAlunoStatus()`, `removeAluno()`
  - `getTurmas()`, `getTurmaById()`, CRUD de turmas
  - frequência: salvar lote, histórico por aluno (`getAlunoHistorico` — procura em `alunos`, depois `lista_espera`, depois Supabase), alertas de faltas consecutivas
  - `addLog({ acao, categoria, detalhes, usuario })` / `getLogs()` — auditoria
- **Regra:** qualquer nova escrita deve passar por aqui para manter cache e banco coerentes.

#### `email/`
- **`email.service.ts`** — envio via nodemailer. Sem `SMTP_*` configurado, apenas registra o conteúdo no log (simulação). Templates HTML:
  - `enviarEmailConfirmacaoInscricao` — ao se inscrever (fila de espera)
  - `enviarEmailAlunoChamado` — ao ser convocado, com link de primeiro acesso
  - `enviarEmailAlertaFaltas` — alerta de faltas consecutivas ao responsável

### 2.5 Módulos de domínio e rotas

#### `alunos/` — inscrições, fila e matrículas
| Arquivo | Função |
|---|---|
| `alunos.controller.ts` | Rotas abaixo |
| `alunos.service.ts` | `create` (valida, grava na fila, envia e-mail de confirmação); `updateStatus` (convoca: cria usuário no Auth, gera link `token_hash`, envia e-mail, move de `lista_espera` para `alunos`); `update`; `remove` (remove do cache e do Supabase, gera log) |
| `aluno-validator.ts` | Validação de CPF, e-mail, telefone, data de nascimento e compatibilidade de idade com a turma |

| Método | Rota | Descrição |
|---|---|---|
| GET | `/alunos` | Lista alunos (ativos + fila) |
| POST | `/alunos` | Nova inscrição (vai para a fila) |
| PATCH | `/alunos/:id/status` | Muda status (ex.: `Ativo` = convocar, com `turma_id`) |
| PATCH | `/alunos/:id` | Edita dados cadastrais |
| DELETE | `/alunos/:id` | Exclui aluno |

#### `turmas/`
`turmas.service.ts` também exporta `extractAgeRange()` (deduz faixa etária a partir do nome, ex.: "6 a 8 anos").

| Método | Rota | Descrição |
|---|---|---|
| GET | `/turmas` | Lista turmas com contagem de vagas |
| GET | `/turmas/exportar-csv` | Exporta CSV |
| POST / PATCH / DELETE | `/turmas`, `/turmas/:id` | CRUD |

#### `frequencias/` — chamada
| Método | Rota | Descrição |
|---|---|---|
| GET | `/frequencias/turma/:turmaId?data=AAAA-MM-DD` | Lista de chamada do dia |
| POST | `/frequencias/batch` | Salva a chamada inteira (`{ turma_id, data, registros[] }`) |
| GET | `/frequencias/turma/:turmaId/alunos-resumo` | Alunos da turma com estatísticas |
| GET | `/frequencias/aluno/:alunoId` | Histórico individual (modal "Ver histórico e faltas") |
| POST | `/frequencias/justificar` | Justifica uma falta |
| GET | `/frequencias/alertas` | Alunos com 3+ faltas consecutivas (usado no sino) |
| POST | `/frequencias/alertas/enviar-email` | Envia alerta ao responsável |
| GET | `/frequencias/minhas-faltas` | Faltas do aluno logado (responsável) |
| GET | `/frequencias/exportar` | Exportação |

#### `admin/` — usuários, professores e auditoria
| Método | Rota | Descrição |
|---|---|---|
| GET/POST/PATCH/DELETE | `/admin/usuarios[/:id]` | Administradores (Supabase Auth) |
| GET/POST/PATCH/DELETE | `/admin/professores[/:id]` | Professores e vínculo com turmas |
| GET / POST | `/admin/logs` | Consultar / registrar log |
| GET | `/admin/logs/exportar` | Exporta logs em CSV |

#### `mural/`
`mural.dto.ts` define o formato da publicação (título, descrição, turma, autor, técnica, imagens[]).

| Método | Rota | Descrição |
|---|---|---|
| GET | `/mural?turmaId=` | Lista publicações |
| POST / PUT / PATCH / DELETE | `/mural`, `/mural/:id` | CRUD de publicações |

#### `relatorios/`
| Método | Rota | Descrição |
|---|---|---|
| GET | `/relatorios/resumo` | Indicadores gerais |
| GET | `/relatorios/fila-espera/csv` · `/pdf` | Fila de espera |
| GET | `/relatorios/frequencias/csv` · `/pdf` | Frequências |

---

## 3. Frontend (`frontend/`)

### 3.1 Configuração

| Arquivo | Função |
|---|---|
| `package.json` | Scripts `dev`, `build`, `preview` |
| `vite.config.ts` | Vite + plugin React + Tailwind |
| `.env.example` | Modelo das variáveis `VITE_*` |
| `.oxlintrc.json` | Lint |
| `index.html`, `src/main.tsx` | Ponto de entrada |
| `src/index.css`, `src/App.css` | Estilos globais / Tailwind |

### 3.2 Rotas (`src/App.tsx`)

| Rota | Componente | Protegida |
|---|---|---|
| `/` | `pages/Portal/Portal.tsx` | não |
| `/inscrever` | `pages/Enrollment/Enrollment.tsx` | não |
| `/login` | `pages/Auth/Login.tsx` | não |
| `/redefinir-senha` | `pages/Auth/ResetPassword.tsx` | não (exige token do e-mail) |
| `/mural` | `pages/Mural/MuralPage.tsx` | não |
| `/responsavel` | `pages/Responsible/ResponsiblePortal.tsx` | `responsavel` |
| `/professor` | `pages/Professor/ProfessorPortal.tsx` | `professor` |
| `/admin` | `pages/Admin/AdminDashboard.tsx` | `admin` |

### 3.3 Bibliotecas internas (`src/lib/`)

| Arquivo | Função |
|---|---|
| `api.ts` | `getApiBase()` (localhost vs. produção), tipos (`Aluno`, `TurmaAlunosResumo`, `AuditLog`…) e funções de API (`fetchHistoricoAluno`, `fetchAlunosPorTurmaComStats`, `justificarFalta`, `fetchLogs`, `exportarLogsCSV`…) |
| `auth.ts` | Tipos `UserRole`/`UserProfile`, sessão no `localStorage` (`getCurrentUser`, `saveUserSession`, `clearUserSession`, `loginWithRole`) e usuários de demonstração ⚠️ |
| `supabase.ts` | Cliente Supabase público (anon key) — usado para login e redefinição de senha |
| `muralService.ts` | CRUD do mural via API com cache/fallback em `localStorage` |
| `mock.ts` | Dados fictícios de apoio/fallback |

### 3.4 Componentes (`src/components/`)

| Arquivo | Função |
|---|---|
| `ui/PrivateRoute.tsx` | Bloqueia rotas por papel; redireciona para `/login` |
| `ui/StudentHistoryModal.tsx` | Modal de histórico do aluno: dados, estatísticas, faltas, justificar, enviar alerta |
| `ui/DatePickerBR.tsx` | Seletor de data no formato brasileiro |
| `ui/Avatar.tsx`, `ui/Badge.tsx`, `ui/SpotBar.tsx` | Elementos visuais reutilizáveis |
| `mural/MuralBoard.tsx` | Galeria do mural (carrossel de imagens, publicar/editar/excluir). Props: `embedded`, `allowPublish` |

### 3.5 Páginas (`src/pages/`)

| Arquivo | O que contém |
|---|---|
| `Portal/Portal.tsx` | Home pública: banner, filtros e cards de turmas ("Há vagas"/"Turma cheia") |
| `Enrollment/Enrollment.tsx` | Formulário em etapas (Aluno → Responsável → Turma → Confirmação), máscaras, validações, regra de maior de idade sem responsável |
| `Auth/Login.tsx` | Login via Supabase com redirecionamento por papel |
| `Auth/ResetPassword.tsx` | Valida `token_hash` (`verifyOtp`) ou `#access_token`, define a senha e já loga o responsável |
| `Mural/MuralPage.tsx` | Mural público |
| `Responsible/ResponsiblePortal.tsx` | Frequência do aluno, mural da turma, sino (faltas ≥ 3 e posts da turma), meus dados |
| `Professor/ProfessorPortal.tsx` | Abas: Diário de Chamada (leitura → **Editar Chamada** → Salvar/Cancelar), Mural, Meus Alunos, Fila de Espera (convocar), Configurações; sino de notificações; menu lateral retrátil |
| `Admin/AdminDashboard.tsx` | Painel completo controlado por `activeMenu`: Alunos, Fila de espera, Turmas, Frequência, Professores, Administradores, Mural, Relatórios, Auditoria, Configurações. Inclui modais (convocar, editar aluno/turma/professor/admin) e o sino de notificações |
| `Admin/ReportsTab.tsx` | Aba de relatórios com gráficos (Recharts) e exportações |

---

## 4. Fluxos principais (passo a passo no código)

### 4.1 Inscrição
1. `Enrollment.tsx` valida e envia `POST /alunos`.
2. `AlunosService.create` → `aluno-validator.ts` → `DatabaseService.createAluno` → insere em `lista_espera` no Supabase.
3. Dispara `EmailService.enviarEmailConfirmacaoInscricao`.

### 4.2 Convocação da fila
1. Admin/Professor clica em "Chamar" → `PATCH /alunos/:id/status` `{ status: 'Ativo', turma_id }`.
2. `AlunosService.updateStatus`: atualiza cache → cria usuário no Supabase Auth (role `responsavel`) → `generateLink(recovery)` → monta `FRONTEND_URL/redefinir-senha?token_hash=…` → envia `enviarEmailAlunoChamado` → remove de `lista_espera` e insere em `alunos` → log.
3. A tela exibe o link para copiar ou enviar por WhatsApp.

### 4.3 Primeiro acesso
`ResetPassword.tsx` → `supabase.auth.verifyOtp({ token_hash, type: 'recovery' })` → `updateUser({ password })` → `saveUserSession` → `/responsavel`.

### 4.4 Chamada
1. Selecionar turma e data → `GET /frequencias/turma/:id?data=`.
2. Tela abre em **modo leitura**; "Editar Chamada" libera os botões Presente/Falta/Justificada.
3. "Salvar" → `POST /frequencias/batch` → recalcula alertas → log.

### 4.5 Alertas e notificações
`GET /frequencias/alertas` (3+ faltas seguidas) + `fetchMural()` alimentam o sino em Admin, Professor e Responsável. No responsável, só aparecem posts da turma do aluno (ou gerais).

---

## 5. Onde mexer — referência rápida

| Quero… | Arquivo(s) |
|---|---|
| Mudar regras de validação da inscrição | `backend/src/alunos/aluno-validator.ts` e `frontend/src/pages/Enrollment/Enrollment.tsx` |
| Alterar texto/visual dos e-mails | `backend/src/email/email.service.ts` |
| Mudar a regra de alerta de faltas | `backend/src/database/database.service.ts` / `frequencias.service.ts` |
| Adicionar uma aba no admin | `frontend/src/pages/Admin/AdminDashboard.tsx` (menu lateral + bloco `activeMenu === "..."`) |
| Nova rota de API | criar método no `*.controller.ts` + `*.service.ts`; função correspondente em `frontend/src/lib/api.ts` |
| Nova tabela | script SQL em `backend/`, carga/sync em `database.service.ts`, incluir no `backup.yml` |
| Mudar URL da API | `frontend/src/lib/api.ts` (`getApiBase`) e `VITE_API_URL` |
| Proteger uma nova página | envolver com `<PrivateRoute requiredRole="...">` em `App.tsx` |
| Registrar auditoria de nova ação | `databaseService.addLog({...})` no service |

---

## 6. Backup (`.github/workflows/backup.yml`)
Executa diariamente às 03:00 UTC (00:00 Brasília) ou manualmente pela aba *Actions*. Exporta via REST as tabelas `alunos`, `turmas`, `frequencias`, `lista_espera` e `logs` em JSON e guarda como artefato. Depende dos secrets `SUPABASE_URL` e `SUPABASE_SERVICE_KEY`. Detalhes em `COMO_FUNCIONA_O_BACKUP.txt`.

---

## 7. Checklist para quem assume o projeto

- [ ] Obter acesso: GitHub, Supabase, Vercel, Render e conta SMTP
- [ ] Rodar backend e frontend localmente (README §3) e os testes
- [ ] Rotacionar a *service role key* e remover o fallback do código
- [ ] Remover credenciais de demonstração do login
- [ ] Configurar SMTP real e `FRONTEND_URL` no Render
- [ ] Conferir *Site URL* e *Redirect URLs* no Supabase Auth
- [ ] Verificar se o backup diário está rodando com sucesso em *Actions*
