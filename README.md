# CDE Odessa Macedo — Sistema de Inscrições, Chamada e Gestão de Turmas

Sistema web do **Centro de Desenvolvimento da Expressão Odessa Macedo** (Secretaria Municipal de Cultura de Bagé/RS) para:

- divulgar as turmas gratuitas de desenho e receber **inscrições online**;
- gerenciar a **fila de espera** e convocar alunos para as turmas;
- registrar a **chamada (frequência)** e alertar sobre **faltas consecutivas**;
- publicar um **mural de obras** dos alunos;
- dar acesso a **administradores, professores e responsáveis**, cada um com seu portal;
- manter **logs de auditoria** de todas as ações relevantes.

> 📘 Guia detalhado de cada módulo e arquivo: [`docs/GUIA_MODULOS_E_ARQUIVOS.md`](docs/GUIA_MODULOS_E_ARQUIVOS.md)
> 📐 Diagramas UML: [`DIAGRAMAS_UML.md`](DIAGRAMAS_UML.md) · Histórico de requisitos: [`DOCUMENTACAO_PROJETO.md`](DOCUMENTACAO_PROJETO.md) · Backup: [`COMO_FUNCIONA_O_BACKUP.txt`](COMO_FUNCIONA_O_BACKUP.txt)

---

## 1. Visão geral da arquitetura

```mermaid
flowchart LR
  U["Usuário (navegador)"] --> FE["Frontend React + Vite (Vercel)"]
  FE -->|"REST / JSON"| BE["Backend NestJS (Render)"]
  FE -->|"Auth (login, redefinir senha)"| SA["Supabase Auth"]
  BE -->|"service role"| DB[("Supabase PostgreSQL")]
  BE --> SA
  BE -->|"SMTP (nodemailer)"| MAIL["Servidor de e-mail"]
  GH["GitHub Actions (cron diário)"] -->|"backup REST"| DB
```

| Camada | Tecnologia | Hospedagem |
|---|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, React Router 7, Recharts, lucide-react | Vercel — `odessamacedo-chamada.vercel.app` |
| Backend | NestJS (Node.js/TypeScript), nodemailer, `@supabase/supabase-js` | Render — `odessamacedochamada.onrender.com` |
| Banco / Auth | Supabase (PostgreSQL + Supabase Auth) | Supabase Cloud |
| Backup | GitHub Actions (`.github/workflows/backup.yml`) | GitHub |

### Princípios de funcionamento importantes

1. **Cache em memória no backend** — o `DatabaseService` mantém os dados (alunos, turmas, frequências, fila, logs) em RAM para respostas instantâneas e sincroniza com o Supabase de forma assíncrona. Ao reiniciar, recarrega do Supabase. Toda escrita deve passar por ele.
2. **Fila de espera ≠ alunos** — inscrições novas vão para a tabela `lista_espera` (status `aguardando`). Ao serem **convocadas**, são removidas de `lista_espera` e inseridas em `alunos` com status `Ativo`.
3. **Autenticação híbrida** — o login tenta o Supabase Auth; o papel (`admin` / `professor` / `responsavel`) vem de `user_metadata.role`. A sessão da aplicação fica no `localStorage` (`cde_user_session`) e é verificada por `PrivateRoute`.
4. **Primeiro acesso do responsável** — ao convocar um aluno, o backend cria o usuário no Supabase Auth e gera um link `…/redefinir-senha?token_hash=…&type=recovery`, enviado por e-mail (e exibido na tela para copiar/WhatsApp).
5. **Datas sempre em pt-BR** (`DD/MM/AAAA`) na interface; no banco/API em ISO (`AAAA-MM-DD`).

---

## 2. Perfis e funcionalidades

| Perfil | Rota | Principais funções |
|---|---|---|
| Público | `/`, `/inscrever`, `/mural` | Ver turmas ("Há vagas"/"Turma cheia"), inscrever-se (formulário em etapas com validação de CPF/telefone/CEP), ver mural |
| Responsável/Aluno | `/responsavel` | Frequência e faltas do aluno, mural da turma, sino de notificações, editar meus dados |
| Professor | `/professor` | Diário de chamada (modo leitura → "Editar Chamada"), alunos e contatos, fila de espera e convocação, mural, notificações |
| Administrador | `/admin` | Alunos, fila, turmas (CRUD), frequência, professores, administradores, mural, relatórios (CSV/PDF), auditoria (logs + exportação), configurações |
| — | `/login`, `/redefinir-senha` | Login e definição de senha via link de e-mail |

---

## 3. Como rodar localmente

Pré-requisitos: **Node.js 20+** e npm.

```bash
git clone git@github.com:heduardowitkoski/odessamacedoChamada.git
cd odessamacedoChamada

# Backend (porta 3000)
cd backend
npm install
cp .env.example .env   # crie o arquivo (ver seção 4) se não existir
npm run start:dev

# Frontend (porta 5173) — em outro terminal
cd ../frontend
npm install
cp .env.example .env
npm run dev
```

Em `localhost`, o frontend aponta automaticamente para `http://localhost:3000` (ver `frontend/src/lib/api.ts`).

### Testes e build

```bash
npm --prefix backend test         # Jest — 35 testes
npm --prefix backend run build    # nest build
npm --prefix frontend run build   # tsc + vite build
```

---

## 4. Variáveis de ambiente

### Backend (`backend/.env` / painel do Render)

| Variável | Obrigatória | Descrição |
|---|---|---|
| `PORT` | não | Porta HTTP (padrão `3000`) |
| `SUPABASE_URL` | sim | URL do projeto Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | sim | Chave *service role* (nunca expor no frontend) |
| `FRONTEND_URL` | sim | URL pública do frontend, usada nos links de e-mail (ex.: `https://odessamacedo-chamada.vercel.app`) |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | para envio real | Sem elas os e-mails são apenas **registrados no log** (modo simulação) |
| `SMTP_FROM` | não | Remetente, ex.: `"CDE Odessa Macedo" <email@dominio>` |

### Frontend (`frontend/.env` / painel da Vercel)

| Variável | Descrição |
|---|---|
| `VITE_API_URL` | URL do backend em produção |
| `VITE_SUPABASE_URL` | URL do Supabase |
| `VITE_SUPABASE_ANON_KEY` | Chave pública *anon* |

### GitHub Actions (Secrets)

`SUPABASE_URL` e `SUPABASE_SERVICE_KEY` — usados pelo backup diário.

---

## 5. Banco de dados (Supabase)

Scripts SQL ficam em `backend/` (rodar no SQL Editor do Supabase, na ordem):

1. `supabase.sql` — tabelas base (`turmas`, `alunos`, `lista_espera`, …)
2. `frequencias.sql` — tabela `frequencias`
3. `update_lista_espera.sql`, `update_turmas_faixa_etaria.sql` — migrações incrementais
4. `seed_turmas.sql`, `seed_novos_alunos.sql` — dados iniciais (opcional)
5. `padronizar_nomes_alunos.sql` — utilitário de limpeza

Tabelas principais: `turmas`, `alunos`, `lista_espera`, `frequencias`, `logs`, `mural`. Usuários (admin, professor, responsável) ficam no **Supabase Auth**, com o papel em `user_metadata.role`; senhas são armazenadas com hash (bcrypt) pelo próprio Supabase.

---

## 6. Deploy

- **Frontend (Vercel):** raiz do projeto = `frontend/`, build `npm run build`, saída `dist/`. Configurar as variáveis `VITE_*`.
- **Backend (Render):** raiz = `backend/`, build `npm install && npm run build`, start `node dist/main`. Configurar as variáveis da seção 4. O plano gratuito "dorme" após inatividade — a primeira requisição pode levar ~50 s.
- **Supabase → Authentication → URL Configuration:** definir *Site URL* = URL da Vercel e incluir `…/redefinir-senha` em *Redirect URLs*.

---

## 7. ⚠️ Pontos de atenção para a nova equipe

| # | Item | Onde | Recomendação |
|---|---|---|---|
| 1 | **Chave service role com fallback embutido no código** (base64) | `backend/src/supabase/supabase.service.ts` | Remover o fallback, **rotacionar a chave** no Supabase e usar só `SUPABASE_SERVICE_ROLE_KEY` |
| 2 | **Credenciais de demonstração** aceitas no login (ex.: `Admin@123456`) | `frontend/src/pages/Auth/Login.tsx`, `frontend/src/lib/auth.ts` | Remover antes de uso real em produção |
| 3 | API sem autenticação/autorização nas rotas (CORS aberto) | `backend/src/main.ts` e controllers | Adicionar Guard validando o JWT do Supabase e o papel |
| 4 | Dados de *fallback*/mock quando a API falha | `ProfessorPortal.tsx`, `ResponsiblePortal.tsx`, `lib/mock.ts`, `lib/muralService.ts` | Trocar por mensagens de erro reais |
| 5 | Componentes muito grandes (`AdminDashboard.tsx` ~4 mil linhas) | `frontend/src/pages/Admin/` | Quebrar em subcomponentes por aba |
| 6 | Pasta `figma/` | raiz | Protótipo de design original — **não é usada em produção** |

---

## 8. Convenções

- Idioma do código e da interface: **português** (nomes de domínio: `aluno`, `turma`, `frequencia`, `lista_espera`).
- Commits no padrão `tipo: descrição` (`feat:`, `fix:`, `docs:`…).
- Toda ação relevante deve gerar log via `databaseService.addLog({ acao, categoria, detalhes, usuario })`.
- Estilo visual: Tailwind, fontes *Plus Jakarta Sans* (títulos) e *Inter* (texto), paleta âmbar/laranja (admin/responsável) e azul (professor), ícones `lucide-react`.
