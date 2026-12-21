<div align="center">

# ⚡ AI Career Coach

### From CV to offer letter — an AI-powered career acceleration platform

Analyze your CV, close your skill gaps, get matched to real jobs, follow a
personalized roadmap, and practice adaptive mock interviews — all in one place.

[![Angular](https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev)
[![.NET](https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![OpenAI](https://img.shields.io/badge/OpenAI-GitHub_Models-412991?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/marketplace/models)
[![Tests](https://img.shields.io/badge/Backend_Tests-67_passing-brightgreen?style=for-the-badge)](backend/AICareerCoach.Tests)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ai-career-coach-nc2y.vercel.app)

[🌐 Live Demo](https://ai-career-coach-nc2y.vercel.app) ·
[▶ Watch Demo](https://drive.google.com/file/d/10NHeSOKbeEpBoNDr-Ev9AhfrHcjUw9n5/view?usp=sharing) ·
[🐛 Report an Issue](https://github.com/MohamedOsama011/ai-career-coach/issues) ·
[💡 Request a Feature](https://github.com/MohamedOsama011/ai-career-coach/issues)

![AI Career Coach — landing page](screenshots/01-landing-hero.png)

</div>

> 🎓 Built as an **ITI graduation project** by a team of four, led by
> [Mohamed Osama](https://github.com/MohamedOsama011).

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Demo Video](#demo-video)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [AI Engineering](#ai-engineering)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Deployment](#deployment)
- [Security](#security)
- [Engineering Challenges](#engineering-challenges)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

Preparing for a tech job is fragmented. Candidates paste their CV into one
tool for feedback, scroll job boards for hours, watch random tutorials for the
"missing" skills, and practice interview questions alone. None of these tools
know the candidate's actual profile.

**AI Career Coach connects the whole journey.** One CV upload becomes the
single source of truth — every feature reads from it and feeds back into it:

| Stage | What the candidate gets |
| :--- | :--- |
| **1. Analyze** | Structured CV feedback, ATS-style score, and prioritized fixes |
| **2. Match** | Real jobs ranked by semantic fit, with explanations and missing skills |
| **3. Upskill** | A gap-driven roadmap with ordered steps and progress tracking |
| **4. Prepare** | Adaptive mock interviews with streamed questions and scorecards |
| **5. Ask** | An AI assistant that answers questions using the candidate's own data |

Behind the scenes, the platform runs **five AI pipelines**, a subscription and
payment system, in-app notifications, and a complete admin back office with
audit logging.

---

## Features

### For Candidates

| Module | What it does |
| :--- | :--- |
| 🔐 **Authentication** | Email/password with JWT access + refresh tokens, Google Sign-In, forgot/reset password via email, role-based access |
| 📄 **CV Intelligence** | Upload a PDF, extract text, and get AI feedback with an overall score, per-dimension scores (keyword match, impact statements, formatting, leadership signals), strengths, missing keywords, and rewrite suggestions |
| 🎯 **Skill Gap Analysis** | Skills extracted from the CV are compared against the target role; gaps are prioritized and can be rescanned as the CV changes |
| 💼 **Semantic Job Matching** | Real jobs synced from Jooble are embedded and ranked against the CV with cosine similarity; each match includes a match score, missing skills, and an AI explanation |
| 🗺️ **Career Roadmap** | The CV embedding retrieves the best-fit roadmap template, then the LLM personalizes it into gap-driven, priority-ordered steps with seniority progression and progress tracking |
| 🎤 **Mock Interviews** | Choose a track, difficulty, and target role; questions stream in real time and adapt to previous answers, hints are available, and sessions end with a validated scorecard and PDF report |
| 💬 **AI Career Assistant** | An agent orchestrator ("Coach") that plans and calls tools in a bounded loop — `get_recommended_jobs`, `get_personal_roadmap`, `analyze_cv`, and `get_user_profile` — with persistent multi-session history and visible tool-call badges |
| 📑 **PDF Reports** | Download CV analysis reports, roadmap reports, and a polished "modified CV" PDF |
| 🔔 **Notifications** | In-app notifications with unread counts, mark-as-read, and admin broadcasts |
| 💳 **Subscriptions & Payments** | Plans with usage limits, Fawaterak checkout, payment confirmation, webhooks, invoices, payment history, and cancellation |
| 👤 **Profile** | Manage personal details, career goals, and account settings |

### For Admins

| Module | What it does |
| :--- | :--- |
| 📊 **Dashboard** | KPIs, user growth, revenue overview, and system health |
| 👥 **User Management** | Search users, inspect details, change roles, delete accounts, download CVs |
| 💼 **Jobs** | Trigger Jooble sync, review sync logs, manage jobs, and re-index embeddings |
| 🗺️ **Roadmap Templates** | Full CRUD plus a **test-match** tool that previews which template a CV would retrieve |
| 🎤 **Interview Monitoring** | Browse sessions, inspect scorecards, abort or delete sessions |
| 💰 **Subscriptions** | Manage plans, inspect subscribers, activate/cancel/extend subscriptions, mark payments as paid, and issue refunds |
| 🧾 **Audit Log** | Every admin action is recorded with actor, target, and timestamp |
| 📈 **Reports** | Generate reports and export users, interviews, payments, and CVs as CSV |
| 🩺 **System Health** | Live checks for the database, LLM, job provider, and file storage |
| 💬 **Chat Moderation** | Review assistant sessions and messages |
| 📢 **Broadcast** | Send notifications to all users or to a specific plan segment |

---

## Screenshots

### Candidate Dashboard

![Candidate dashboard](screenshots/03-dashboard.png)

> A live snapshot of the candidate's trajectory: CV score, roadmap progress,
> interview readiness, skills gap bars, and the next recommended actions.

### CV Analysis

![CV analysis](screenshots/04-cv-analysis.png)

> Upload a CV once and get an overall score, per-dimension breakdowns (keyword
> match, impact statements, formatting, leadership signals), strengths, and
> prioritized improvement suggestions.

| Job Matches | Career Roadmap |
| :---: | :---: |
| ![Job matches](screenshots/05-job-matches.png) | ![Career roadmap](screenshots/06-career-roadmap.png) |
| Real jobs ranked by semantic fit, each with a match score, explanation, and missing skills | Gap-driven, priority-ordered steps with seniority progression and progress tracking |

| Skills Gap Analysis | Mock Interview |
| :---: | :---: |
| ![Skills gap analysis](screenshots/07-skills-gap.png) | ![Mock interview](screenshots/08-mock-interview.png) |
| CV skills compared against the target role, with prioritized gaps | Adaptive, streamed interview questions with hints and a validated scorecard |

### AI Career Assistant

![AI career assistant](screenshots/09-ai-assistant.png)

> The "Coach" agent widget — a floating assistant that answers questions and
> calls real tools against the candidate's own data, with past sessions and
> suggested prompts.

### Admin Dashboard

![Admin dashboard](screenshots/10-admin-dashboard.png)

> The admin back office: platform KPIs, revenue and subscription metrics, quick
> access to user, job, roadmap, interview, payment, and chat moderation tools,
> audit logs, reports, and system health checks.

### Interactive Landing Demo

![Interactive career demo](screenshots/02-interactive-demo.png)

> The landing page features an interactive 7-step "see it in action" demo with
> four preset candidate profiles, scroll-driven storytelling, dark/light themes,
> and a fully responsive layout.

---

## Demo Video

[![Watch the AI Career Coach demo](screenshots/11-demo-video.jpg)](https://drive.google.com/file/d/10NHeSOKbeEpBoNDr-Ev9AhfrHcjUw9n5/view?usp=sharing)

> A 2-minute walkthrough of the live platform (1080p, with audio). Click the
> thumbnail to watch on Google Drive.

**What the demo covers:**

- Uploading a CV and generating AI feedback: overall score, per-dimension
  scores, prioritized suggestions, strengths, and missing keywords
- Semantic job matching with match scores, explanations, and skills to develop
- A personalized career roadmap with seniority progression, ordered steps, and
  PDF export
- An adaptive mock interview with progress tracking, hints, and follow-up
  questions
- Subscription plans and billing
- The "Coach" AI assistant widget, including suggested prompts and past sessions
- The admin back office: job sync and management, plus broadcast notifications

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Angular 21 (standalone components, signals, lazy routes, functional guards/interceptors), TypeScript 5.9, Angular Material, RxJS, GSAP + ScrollTrigger, Chart.js (ng2-charts), marked + DOMPurify, PapaParse |
| **Backend** | ASP.NET Core 8, three-layer architecture (API / BLL / DAL), EF Core 8, ASP.NET Identity, JWT Bearer auth, Swagger (Swashbuckle), QuestPDF, PdfPig, MailKit, OpenAI .NET SDK |
| **Database** | SQL Server, EF Core migrations, embedding vectors stored as JSON `float[]` with a custom `ValueComparer` |
| **AI** | GitHub Models (`gpt-4o-mini`), `text-embedding-3-small`, function calling, embedding retrieval, cosine similarity, Server-Sent Events streaming |
| **Integrations** | Jooble (job sync), Fawaterak (payments + webhooks), Google OAuth, MailKit SMTP, Logo.dev |
| **Testing** | xUnit + Moq + EF Core InMemory (67 backend tests), Vitest (Angular) |
| **DevOps** | Vercel (frontend), MonsterASP (API + SQL Server), Swagger, GitHub Actions (planned) |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["Angular 21 SPA"]
        UI["Landing · Dashboard · Admin"]
    end

    subgraph API[".NET 8 API"]
        CTRL["Controllers<br/>JWT + role authorization"]
        BLL["BLL<br/>Services · AI pipelines"]
        HOST["JobSyncHostedService"]
    end

    DB[("SQL Server<br/>EF Core 8")]
    LLM["GitHub Models<br/>gpt-4o-mini"]
    EMB["text-embedding-3-small"]
    JOOBLE["Jooble API"]
    FAW["Fawaterak"]
    GOOGLE["Google OAuth / SMTP"]

    UI -->|HTTPS + JWT| CTRL
    CTRL --> BLL
    BLL --> DB
    HOST --> JOOBLE
    HOST --> EMB
    BLL --> LLM
    BLL --> EMB
    BLL --> FAW
    BLL --> GOOGLE
```

**Layered design:**

- **API** — thin controllers, JWT authentication, role-based authorization, and a
  fail-closed fallback policy (every endpoint requires an authenticated user
  unless it explicitly opts out with `[AllowAnonymous]`).
- **BLL** — business rules, DTOs, AI pipelines, payment logic, and external
  integrations. Services are interface-driven and covered by unit tests.
- **DAL** — entities, `AICareerCoachDbContext`, repositories, migrations, and
  startup seeders (roles, admin, roadmap templates, subscription plans).

```text
AICareerCoach/
├── backend/
│   ├── AICareerCoach.API/        # Controllers, Program.cs, auth, Swagger
│   ├── AICareerCoach.BLL/        # Services, AI pipelines, DTOs, integrations
│   ├── AICareerCoach.DAL/        # Entities, DbContext, migrations, seeders
│   ├── AICareerCoach.Tests/      # xUnit + Moq unit tests
│   └── AICareerCoach.sln
├── frontend/
│   ├── src/app/core/             # Guards, interceptors, models, services, store
│   ├── src/app/features/         # auth, cv, dashboard, jobs, roadmap, interview,
│   │                             # skills, profile, subscription, admin, landing
│   ├── src/app/layouts/          # Auth and main layouts
│   ├── src/app/shared/           # Reusable UI
│   └── vercel.json               # SPA rewrites + production build config
├── screenshots/
└── README.md
```

---

## AI Engineering

This is the core of the project: five production-oriented AI pipelines built on
top of each other, with the candidate's CV as shared context.

| Capability | Technique | Why |
| :--- | :--- | :--- |
| CV feedback | Structured LLM output + per-user cache | Consistent scores without re-billing every request |
| Job matching | Embeddings + cosine similarity + LLM explanation | Understands meaning, not just keywords |
| Career roadmap | Embedding retrieval over curated templates + LLM personalization | Grounded plans based on approved content |
| Mock interviews | SSE streaming + adaptive context + validated scorecards | Natural conversation with reliable output |
| Chat assistant | Function-calling agent orchestrator (bounded loop) | Real actions on user data, not a scripted chatbot |

### 1. CV Intelligence

```text
PDF upload → PdfPig text extraction → prompt with strict JSON schema
→ overall score (0–100) + keyword match, impact statements, formatting,
  leadership signals + strengths + missing keywords + rewrite suggestions
→ cached in AiFeedbackCaches per user
```

The prompt enforces integer scores and a fair weighted overall score. Results
are cached and invalidated when a new analysis is generated.

### 2. Semantic Job Matching

```text
Jooble API (background hosted service)
  → normalize + extract required skills
  → embed each job (text-embedding-3-small) and store in JobEmbeddings
  → embed the candidate's CV text
  → rank all jobs with cosine similarity
  → LLM explains the fit and lists missing skills
```

Jobs sync on a configurable interval in a hosted background service, and
admins can trigger a sync or re-index embeddings manually.

### 3. Personalized Roadmap (retrieval + generation)

```text
curated roadmap templates, embedded once at startup or by an admin
  → embed the candidate's CV
  → retrieve the closest template by cosine similarity
    (or use an explicitly requested track)
  → LLM generates gap-driven, priority-ordered steps
  → persisted as a user roadmap with a template snapshot
  → progress tracked per step; "rescan gaps" refreshes the analysis
```

Admins can preview the retrieval result with the template **test-match**
endpoint before publishing changes.

### 4. Adaptive Mock Interviews

```text
track + difficulty + target role
  → questions generated from the CV and previous transcript
  → answers submitted with Accept: text/event-stream → SSE token streaming
  → hints on demand
  → validated JSON scorecard (overall score, letter grade, strengths,
    areas for improvement, per-question analysis) with retry + normalization
  → PDF report, or convert weaknesses into new roadmap steps
```

If the LLM fails after retries, a curated fallback question keeps the
interview moving instead of breaking the session.

### 5. Agentic Chat Assistant (Agent Orchestrator + Tool Calling)

"Coach" is not a scripted chatbot — it is a **function-calling agent loop**.
The model reasons about the user's question, decides whether it needs live
data, calls one or more tools, observes the JSON results, and either calls
another tool or produces a grounded final answer. Every step is orchestrated,
bounded, persisted, and auditable.

```mermaid
sequenceDiagram
    participant U as User
    participant API as ChatController
    participant ORC as ChatAssistantService
    participant DB as SQL Server
    participant LLM as gpt-4o-mini
    participant TOOL as AgentToolExecutor

    U->>API: POST /api/chat/sessions/{id}/messages
    API->>ORC: SendMessageAsync(userId, sessionId, message)
    ORC->>DB: Load session + messages, verify ownership
    ORC->>ORC: Rehydrate OpenAI history incl. tool calls and results
    ORC->>DB: Save user message, auto-title session

    loop Agent loop, max 5 iterations, 30s timeout per LLM call
        ORC->>LLM: Conversation + 4 tool definitions
        alt Tool call requested
            LLM-->>ORC: tool call(s)
            ORC->>DB: Persist assistant tool-calls JSON
            ORC->>TOOL: ExecuteAsync(userId, toolName, args)
            TOOL->>TOOL: Dispatch to existing BLL service
            TOOL-->>ORC: JSON result or error JSON
            ORC->>DB: Persist tool result with ToolCallId and ToolName
        else Final answer
            LLM-->>ORC: Assistant message
            ORC->>DB: Persist assistant message
            ORC-->>API: Session DTO with toolsUsed
            API-->>U: Rendered answer + tool badges
        end
    end

    Note over ORC,U: LLM failure or iteration limit returns a friendly fallback
```

**How the orchestrator works:**

| Step | What happens |
| :--- | :--- |
| **1. Ownership check** | The session is loaded with `Id == sessionId && UserId == userId`; another user's session can never be read or written |
| **2. Context rehydration** | The last **20 messages** are rebuilt into typed OpenAI messages, restoring persisted tool-call JSON, tool-call IDs, and tool results so the model remembers earlier tool calls across turns |
| **3. Auto-titling** | The first message becomes the session title (first 50 characters) |
| **4. Bounded agent loop** | Up to **5 iterations**; each LLM call has a **30s timeout**, `temperature 0.4`, and an **800-token** output cap |
| **5. Tool dispatch** | On `FinishReason.ToolCalls`, the tool-call JSON is persisted, each tool runs through `AgentToolExecutor`, and the JSON result is appended for the next iteration |
| **6. Final answer** | A non-tool completion is persisted and returned; the DTO strips internal tool rows and attaches `toolsUsed` to the assistant message |
| **7. Failure recovery** | LLM exceptions are logged and replaced with a friendly persisted fallback; hitting the iteration cap returns a rephrase prompt; tool errors never throw to the client |
| **8. Persistence** | Every user, assistant, and tool message is stored in `ChatMessages` with a deterministic `OrderIndex`, and the session timestamp is refreshed |

**Tools available to the agent:**

| Tool | Delegates to | Returns | Example prompt |
| :--- | :--- | :--- | :--- |
| `get_recommended_jobs` | `IJobRecommendationService` | Top matches with scores, explanations, missing skills, and external URLs | "Find me .NET jobs" |
| `get_personal_roadmap` | `IUserRoadmapService` | Target role, seniority gap, ordered steps, and skills gap analysis | "Show me the Backend roadmap" |
| `analyze_cv` | `ICvFeedbackService` | Overall score, top 5 prioritized suggestions, strengths, and missing keywords | "Analyze my CV" |
| `get_user_profile` | `IUserService` | Name, email, career goal, `hasCV` flag, and roles | "What's my career goal?" |

**Guardrails and limits:**

- **No `userId` from the LLM.** Tools take zero parameters; the executor binds
  every call to the `userId` extracted from the JWT. The model cannot request
  another user's data, which makes cross-tenant IDOR impossible by design.
- **Grounded answers only.** The system prompt forbids inventing jobs,
  roadmaps, or CV feedback, forbids claiming a tool was used unless it actually
  returned, requires matching the user's language (English or Arabic), and
  declines medical/legal/financial advice.
- **Errors are data, not crashes.** Known exceptions become
  `{ "error": "..." }` for the model to explain; unexpected exceptions are
  logged and masked as `Tool '<name>' failed temporarily.` before being fed
  back to the LLM.
- **Bounded cost and latency.** 5 iterations, 30s per call, 800 output tokens,
  20-message history window, and low temperature keep agent runs predictable.
- **Safe rendering.** Assistant Markdown is sanitized with DOMPurify before
  display; internal tool rows are never exposed to the client.
- **Moderation.** Sessions are user-scoped, and admins can review assistant
  conversations in the **Chat Moderation** screen.

**Frontend experience:**

- Floating "Coach" widget for authenticated users, with past sessions, new chat,
  auto-generated titles, and relative timestamps.
- Four starter prompt chips: "Find me .NET jobs", "Analyze my CV", "Show me the
  Backend roadmap", and "What's my career goal?".
- Optimistic user bubbles, rotating progress labels ("Thinking…", "Searching
  jobs…", "Analyzing CV…"), and 60s client timeout for agent turns.
- Tool badges with icons under each answer showing exactly which tools were
  executed; 2,000-character input limit and Enter-to-send handling.

### 6. Reliability & Cost Controls

- **Schema validation + retries** for roadmaps, scorecards, CV feedback, and
  skill extraction, with normalization and safe fallbacks.
- **Caching** of CV feedback per user.
- **Embed-once indexing** for roadmap templates and incremental indexing for jobs.
- **Fail-closed authorization** so new endpoints are protected by default.
- **Streaming** via Server-Sent Events for interview answers.
- **Bounded agent loops** (5 iterations, 30s timeouts, 800-token cap) with
  persisted tool transcripts, JSON error results, and friendly fallbacks.

---

## Getting Started

### Prerequisites

| Tool | Version |
| :--- | :--- |
| .NET SDK | 8.0 |
| Node.js | 20+ |
| SQL Server | 2019+ or LocalDB |
| `dotnet-ef` | 8.x (install below) |

### 1. Clone the repository

```bash
git clone https://github.com/MohamedOsama011/ai-career-coach.git
cd ai-career-coach
```

### 2. Configure and run the backend

From the `backend` folder:

```bash
cd backend

# One-time: install the EF Core CLI matching .NET 8
dotnet tool install --global dotnet-ef --version 8.*

dotnet restore AICareerCoach.sln

# Required secrets — store them with user-secrets, never in appsettings.json
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=.;Database=AICareerCoach;Trusted_Connection=True;TrustServerCertificate=True" --project AICareerCoach.API
dotnet user-secrets set "Jwt:Key" "<a-random-key-at-least-32-characters-long>" --project AICareerCoach.API
dotnet user-secrets set "Jwt:Issuer" "AICareerCoach" --project AICareerCoach.API
dotnet user-secrets set "Jwt:Audience" "AICareerCoachClient" --project AICareerCoach.API
dotnet user-secrets set "GitHub:Token" "<github-token-with-models-access>" --project AICareerCoach.API

# Create / update the database
dotnet ef database update --project AICareerCoach.DAL --startup-project AICareerCoach.API

# Run (the https profile matches the frontend dev API URL)
dotnet run --project AICareerCoach.API --launch-profile https
```

- API: `https://localhost:7222`
- Swagger UI (Development only): `https://localhost:7222/swagger`

> On first start the API seeds roles, an admin account, roadmap templates, and
> subscription plans, then generates embeddings for the roadmap templates.

### 3. Run the frontend

In a new terminal, from the repository root:

```bash
cd frontend
npm ci
npm start
```

- App: `http://localhost:4200`

The development environment (`src/environments/environment.ts`) points to
`https://localhost:7222`, so run the backend with the `https` launch profile.
The production build points to `https://aicoach.runasp.net`.

---

## Configuration

All backend settings live under `backend/AICareerCoach.API` and can be supplied
through user-secrets, environment variables, or an untracked
`appsettings.Production.json`.

| Key | Purpose | Required |
| :--- | :--- | :---: |
| `ConnectionStrings:DefaultConnection` | SQL Server connection string | ✅ |
| `Jwt:Key` / `Jwt:Issuer` / `Jwt:Audience` | JWT signing and validation | ✅ |
| `GitHub:Token` | GitHub Models token for chat, embeddings, and generation | ✅ |
| `Emailsettings:host` / `port` / `Email` / `Password` | SMTP for password-reset emails | ✅ for reset flow |
| `AppSettings:BaseUrl` / `FrontendBaseUrl` | Links embedded in emails | Optional |
| `Google:ClientId` | Google Sign-In token validation | Optional |
| `Jooble:ApiKey` + `Jooble:*` | Real job sync (base URL, countries, keywords) | Optional |
| `JobsSync:Enabled` / `InitialDelaySeconds` / `IntervalHours` | Background sync schedule | Optional |
| `Fawaterak:ClientId` / `ClientSecret` / `TokenUrl` / `BaseUrl` / `HashApiKey` | Payments, webhooks, and hash validation | Optional |
| `LogoDev:ApiKey` | Company logos for job cards | Optional |

> ⚠️ **Never commit real secrets.** The repository's `.gitignore` excludes
> `appsettings.Production.json`, `.env`, and uploaded CVs (`wwwroot/`).

---

## API Reference

- **Base URL (local):** `https://localhost:7222/api`
- **Base URL (production):** `https://aicoach.runasp.net/api`
- **Interactive docs:** `https://localhost:7222/swagger` (Development only)

All endpoints require a valid JWT by default; public endpoints are explicitly
marked `[AllowAnonymous]`.

| Area | Endpoints |
| :--- | :--- |
| **Auth** — `/api/auth` | `register`, `login`, `google-login`, `refreshtoken`, `logout`, `logoutall/{id}`, `ForgotPassword`, `ResetPassword`, `changepassword`, `profile` |
| **CV** — `/api/cv` | `POST upload`, `GET my`, `GET {cvId}/text`, `DELETE {cvId}` |
| **AI** — `/api/ai` | `GET cv-feedback` |
| **PDF** — `/api/pdf` | `GET cv-report`, `GET roadmap-report`, `POST modified-cv` |
| **Jobs** — `/api/job` | `GET recommendations`, `POST sync`, `GET sync-status`, `POST index-embeddings`, CRUD |
| **Roadmap** — `/api/roadmap` | `POST generate`, `GET my-roadmap`, `POST rescan-gaps`, `POST index-template-embeddings` |
| **Interview** — `/api/interview` | `GET options`, `POST sessions`, `GET sessions/active`, `POST sessions/{id}/answers` (SSE), `POST sessions/{id}/hint`, `GET sessions/{id}/scorecard`, `POST sessions/{id}/convert-to-roadmap`, `DELETE sessions/{id}` |
| **Chat** — `/api/chat` | `POST sessions`, `GET sessions`, `GET sessions/{id}`, `POST sessions/{id}/messages` |
| **Notifications** — `/api/notification` | `GET unread-count`, `POST {id}/read`, `POST read-all` |
| **Subscriptions** — `/api/usersubscription` | `GET my`, `GET status`, `GET my/payments`, `GET payments/{id}/invoice`, `POST {id}/cancel`, analytics |
| **Payments** — `/api/fawaterak` | `create-payment`, `confirm-payment`, `get-transaction-data`, success webhooks |
| **Admin** — `/api/admin/*` | `statistics`, `users`, `user-management`, `cvs`, `sync-logs`, `reports`, `reports/export`, `health`, `broadcast`, `audit-logs`, `chat-sessions`; subscription, roadmap-template, and interview management |

---

## Testing

```bash
# Backend — xUnit + Moq + EF Core InMemory
dotnet test backend/AICareerCoach.Tests/AICareerCoach.Tests.csproj

# Frontend — Vitest via Angular CLI
cd frontend
npm test
```

The **67 backend tests** focus on business logic: authentication, CV feedback,
skill extraction, job recommendations, roadmap generation, mock interviews,
subscriptions and limits, Fawaterak payment flows and token handling, admin
subscription operations, and chat assistant session lifecycle
(`ChatAssistantServiceTests`).

---

## Deployment

| Part | Platform | Notes |
| :--- | :--- | :--- |
| **Frontend** | [Vercel](https://ai-career-coach-nc2y.vercel.app) | `vercel.json` sets the production build (`ng build --configuration production`), output directory, and SPA rewrites |
| **API + Database** | MonsterASP (`aicoach.runasp.net`) | ASP.NET Core 8 + SQL Server; Swagger is disabled outside Development |
| **Configuration** | Environment / user-secrets | Production values are kept out of version control |

Frontend production API URL: `frontend/src/environments/environment.prod.ts`.

---

## Security

- **JWT authentication** with refresh tokens, token validation (issuer,
  audience, lifetime, signing key), and logout-all support.
- **Role-based authorization** for admin endpoints, with a **fallback policy**
  that requires authentication on every endpoint unless explicitly anonymous.
- **ASP.NET Identity** password hashing and configurable password policy.
- **Payment webhooks** validated with HMAC-SHA256 using `Fawaterak:HashApiKey`.
- **Admin audit log** with actor, target, and timestamp for sensitive actions.
- **Uploaded CVs** are stored under `wwwroot/` (git-ignored) and never tracked.
- **Markdown rendering** in chat is sanitized with DOMPurify before display.
- **CORS** is restricted to the configured frontend origins.

---

## Engineering Challenges

- **LLMs do not guarantee valid JSON.** Every structured AI response goes
  through schema validation, retry-with-correction prompts, and normalization
  or fallback paths (including fallback interview questions).
- **Embedding cost and latency.** Roadmap templates are embedded once, job
  embeddings are indexed incrementally, and CV feedback is cached per user.
- **Streaming without breaking UX.** Interview answers use Server-Sent Events
  with explicit error/done events so the client can recover gracefully.
- **Consistent auth posture.** A fallback authorization policy makes new
  endpoints secure by default instead of relying on developers to remember
  `[Authorize]`.
- **Payments need to be reliable.** The checkout → confirm → webhook flow is
  backed by hash validation, payment status transitions, and audit logging.
- **Vectors in a relational database.** Embeddings are stored as JSON `float[]`
  in SQL Server with a custom `ValueComparer` for change tracking.
- **Agent autonomy without losing control.** The chat assistant runs an
  LLM-driven tool loop, but every tool is argument-free and bound to the JWT
  user, iterations and timeouts are capped, and every tool call is persisted —
  so the model can act on real data without roaming outside the user's account
  or the request budget.
- **One profile, many AI features.** All pipelines share the candidate's CV,
  target role, and roadmap so the product feels coherent rather than like
  separate demos.

---

## Roadmap

- [ ] Docker Compose for one-command local setup
- [ ] Dedicated vector database (pgvector / Qdrant) for large-scale matching
- [ ] GitHub Actions CI: build, test, and deploy on every pull request
- [ ] End-to-end tests with Playwright
- [ ] Recruiter portal with candidate search
- [ ] Resume builder with live preview
- [ ] Arabic / English interface localization

---

## Author

**Mohamed Osama** — Team Lead & Full-Stack Developer

- GitHub: [@MohamedOsama011](https://github.com/MohamedOsama011)
- Repository: [MohamedOsama011/ai-career-coach](https://github.com/MohamedOsama011/ai-career-coach)

> This project was built as an **ITI graduation project** by a team of four.
> Mohamed Osama led the team and worked across the stack — Angular frontend,
> .NET backend, and the AI pipelines.

---

<div align="center">

**Built with Angular 21, ASP.NET Core 8, and a lot of ☕**

</div>
