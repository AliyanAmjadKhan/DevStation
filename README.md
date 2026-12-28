<div align="center">

# DevStation

**A local-first, agentic AI workstation: you are the Boss, a team of AI employees does the work, and nothing ships without your approval.**

[![CI](https://github.com/YOUR-USERNAME/DevStation/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR-USERNAME/DevStation/actions/workflows/ci.yml)
![Node](https://img.shields.io/badge/node-%E2%89%A5%2022.13-339933?logo=node.js&logoColor=white)
![Tests](https://img.shields.io/badge/tests-66%20passing-2ea44f)
![Coverage](https://img.shields.io/badge/coverage-91%25%20lines-2ea44f)
![Vulnerabilities](https://img.shields.io/badge/npm%20audit-0%20vulnerabilities-2ea44f)
![Local AI](https://img.shields.io/badge/AI-100%25%20local%20(Ollama)-0e7c86)
![Offline](https://img.shields.io/badge/works-offline-0e7c86)

<img src="docs/screenshots/13-dashboard.png" alt="DevStation dashboard" width="900">

</div>

---

## Table of contents
- [What is DevStation?](#what-is-devstation)
- [Features](#features)
- [How it works](#how-it-works)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [Security](#security)
- [Testing and quality](#testing-and-quality)
- [CI/CD](#cicd)
- [Design recovery tool](#design-recovery-tool)
- [Project status and roadmap](#project-status-and-roadmap)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Team and course context](#team-and-course-context)

---

## What is DevStation?

DevStation is an **agentic AI project**: a small company of role-based AI employees that work for one human, **the Boss**. You describe a project in plain language (English or Roman Urdu), an AI analyst gathers the requirements, you approve them, and an AI developer turns the approved requirements into a working website that you can preview inside the app.

- **Workflow with approval gates.** A project moves through seven stages. Every stage ends with a Boss decision: approve, request changes, or reject. Only a signed-in human can decide.
- **Local-first and offline.** The language model runs on your own computer through [Ollama](https://ollama.com). No cloud account, no API key, no data leaves the machine. The app itself has no external resources.
- **Honest by design.** If the model is offline, slow or returns an incomplete page, the task is marked **Failed** with a readable reason. It is never shown as a success.
- **Everything is versioned.** Every document and website is saved as a numbered version you can read, compare and download.

## Features

| Area | What you get |
|---|---|
| **Requirements (Stage 1)** | Chat with the analyst **Faryal**; a structured 11-section requirements document; edit, regenerate, review; or press **Quick** to fill a general template instantly with no AI call |
| **Approvals** | A Boss Approval Center with the analyst’s review, the document and its version history; approve, request revision or reject |
| **Quick Build (Stage 4)** | **Aliyan** writes a complete single-file website (HTML, CSS, JavaScript) from the approved requirements; background task with progress, cancel, **sandboxed live preview**, code view, download, versions and change requests (“make the colours darker”) |
| **Model Manager** | Connect to Ollama, list / select / download / delete models, send a test prompt, honest connection states |
| **Virtual Office** | A 3D office (Three.js) where each AI employee walks to a desk when a real task is running |
| **Live dashboard** | CPU and RAM gauges, AI workforce, running tasks, pending approvals, real-time activity feed (Server-Sent Events) |
| **Pipelines view** | An interactive model of the planned delivery workflow with run, pause, resume, restart and speed controls |
| **Security** | scrypt passwords, CSRF tokens, CSP, rate limiting, per-account isolation, sandboxed AI output |
| **Quality** | 66 automated tests, ESLint static analysis, GitHub Actions CI, CodeQL, dependency audit |

## How it works

| Stage | Name | AI employee | Status |
|---|---|---|---|
| 1 | Requirements Gathering | Faryal (AI Project Manager) | ✅ Implemented with a real local model |
| 2 | Software Architecture | Abubakar | 🔜 State and approval gate only |
| 3 | UI/UX Design | Zaryab | 🔜 State and approval gate only |
| 4 | Frontend Development | Aliyan | ✅ **Quick Build** implemented |
| 5 | Quality Assurance | Farwa | 🔜 State and approval gate only |
| 6 | Cybersecurity Review | Ertugrul | 🔜 State and approval gate only |
| 7 | Final Delivery | Faryal | 🔜 State and approval gate only |

```mermaid
stateDiagram-v2
    [*] --> LOCKED
    LOCKED --> READY: previous stage approved
    READY --> IN_PROGRESS: work starts
    IN_PROGRESS --> AWAITING_BOSS: submit to Boss
    AWAITING_BOSS --> APPROVED: Boss approves
    AWAITING_BOSS --> REVISION_REQUESTED: Boss requests changes
    AWAITING_BOSS --> REJECTED: Boss rejects
    REVISION_REQUESTED --> AWAITING_BOSS: new version submitted
    APPROVED --> [*]
```

> **Honest note.** Stage 1 and the Quick Build part of Stage 4 do real AI work. The other stages already have their state machine, database rules and approval gates, but their AI work is on the [roadmap](#project-status-and-roadmap). The **Pipelines** page is a visual model of the planned workflow; it does not run real Git, build or deployment commands.

## Screenshots

<table>
  <tr>
    <td><img src="docs/screenshots/05-requirements.png" alt="Requirements chat and document"><br><sub><b>Requirements:</b> chat with Faryal and the structured document</sub></td>
    <td><img src="docs/screenshots/07-approvals.png" alt="Boss approval center"><br><sub><b>Approvals:</b> only the Boss can decide</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/10-build-preview.png" alt="Quick Build preview"><br><sub><b>Quick Build:</b> the website in a sandboxed preview</sub></td>
    <td><img src="docs/screenshots/17-office.png" alt="3D virtual office"><br><sub><b>Virtual Office:</b> 3D office driven by real task status</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/02-models.png" alt="Model manager"><br><sub><b>Model Manager:</b> connect Ollama and pick a model</sub></td>
    <td><img src="docs/screenshots/21-light-dashboard.png" alt="Light theme"><br><sub><b>Themes:</b> dark by default, light on request</sub></td>
  </tr>
</table>

<sub>Screenshots were taken against a scripted stand-in for Ollama so that they are reproducible; with a real model the wording of the AI replies will differ.</sub>

## Quick start

### Prerequisites
- **Node.js 22.13 or newer** (`node -v`). SQLite comes built into Node, so no database to install.
- **Ollama** from [ollama.com](https://ollama.com/download) and at least one model.

| RAM | Suggested model | Command |
|---|---|---|
| 8 GB | Llama 3.2 3B (fast, simpler answers) | `ollama pull llama3.2:3b` |
| 16 GB | Qwen 2.5 7B (better answers) | `ollama pull qwen2.5:7b` |

### Run it

```bash
git clone https://github.com/YOUR-USERNAME/DevStation.git
cd DevStation
npm install
npm start          # http://localhost:3000
```

On **Windows** you can simply double-click `start-windows.bat`; it installs the dependencies on first run and opens the browser.

### First project in 7 steps
1. Open `http://localhost:3000` and **register**. The first account becomes the owner.
2. **Model Manager** → check that Ollama is *Connected* → **Use this model** → **Send test prompt**.
3. **New Project** → give it a name and a short idea → **Create project**.
4. Chat with **Faryal** until she has enough detail, then **Generate requirements**. (If the model is slow, press **Quick: send to Boss** to use the instant template.)
5. **Faryal reviews → submit to Boss**.
6. **Approvals** → read the document → **Approve**.
7. Open the project → **Build website** → watch **Aliyan** work, then use **Preview**, **Code**, **Download**, or type a change and press **Apply changes**.

## Configuration

All settings are optional environment variables (or lines in a `.env` file, which is git-ignored).

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `HOST` | `127.0.0.1` | Bind address (keep it local unless you add HTTPS) |
| `OLLAMA_URL` | `http://localhost:11434` | Where the Ollama daemon listens |
| `DEVSTATION_DATA_DIR` | `./data` | SQLite database and backups |
| `DEVSTATION_WORKSPACES_DIR` | `./workspaces` | Per-project files (requirements, `src/` websites) |
| `SESSION_TTL_HOURS` | `168` | How long a sign-in lasts |
| `COOKIE_SECURE` | `false` | Set to `true` when served over HTTPS |

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    SPA["Single-page app<br/>ES modules"]
    O3D["3D virtual office<br/>Three.js"]
    PREV["Sandboxed preview<br/>iframe"]
  end
  subgraph Server["Node.js server (Express)"]
    SEC["Security middleware<br/>CSP · CSRF · sessions"]
    API["REST routes<br/>45 endpoints"]
    SVC["Services<br/>runner · Ollama · deliverables · event bus"]
  end
  DB[("SQLite<br/>14 tables")]
  FS[("Workspace folders")]
  OLL["Ollama daemon<br/>local LLM"]
  SPA -->|"HTTP JSON + SSE"| SEC --> API --> SVC
  SVC --> DB
  SVC --> FS
  SVC -->|"HTTP :11434"| OLL
  API -. "sandboxed HTML" .-> PREV
  SPA --- O3D
```

Dependencies point **downward only**: browser code never imports server code, routes use services, services use the data layer.

```text
DevStation/
├── client/            Single-page app (no framework, no build step)
│   ├── js/views/      One file per screen
│   ├── js/office3d.js 3D virtual office (Three.js)
│   └── vendor/        Three.js and fonts, bundled so the app works offline
├── server/
│   ├── index.js       Express app and composition root
│   ├── routes/        REST API (auth, projects, intake, approvals, build, ollama, ...)
│   ├── middleware/    Security: CSP, CSRF, sessions, rate limit
│   ├── lib/           Shared helpers (ownedProject)
│   └── db/            SQLite, migrations, backups
├── services/          Domain logic
│   ├── ollama/        Ollama client and error mapping
│   ├── agents/        Roster, prompts, requirements template
│   ├── orchestration/ Task runner (queue, cancel, retry) and stage definitions
│   ├── events/        Event bus (Server-Sent Events)
│   └── deliverables.js  Versioned documents and websites
├── tests/             66 automated tests
├── scripts/           Build check used by CI
├── tools/design-recovery/   Recovers the dependency and call graphs from the code
├── docs/              Design notes, Git workflow, secure review, screenshots
└── .github/           CI workflow and pull-request template
```

## Security

- **Passwords**: scrypt with a random salt; unknown users still cost a hash check so timing does not reveal accounts.
- **Sessions**: random token, only its SHA-256 is stored; `HttpOnly` + `SameSite=Lax` cookie.
- **CSRF** token on every write, compared in constant time, plus an `Origin` check.
- **Browser hardening**: strict Content-Security-Policy, no framing, no-store caching, 100 KB JSON limit, rate-limited sign-in.
- **Isolation**: every project query is scoped to the signed-in account; only the owner can change the Ollama endpoint.
- **Human approval only**: the decision route needs a human session, and the database requires `decided_by` and `decided_at` for every decided approval.
- **Untrusted AI output**: generated websites are served with `sandbox; default-src 'none'` and shown in `<iframe sandbox="allow-scripts">` (no cookies, no network, no access to the app).
- **Dependencies**: two runtime packages (Express, Three.js); `npm audit` reports 0 vulnerabilities and CodeQL runs in CI.

See [`docs/SECURE_CODE_REVIEW.md`](docs/SECURE_CODE_REVIEW.md) for the review checklist, including two open observations (secure cookie default and an in-memory rate limiter) to fix before exposing the app on a network.

## Testing and quality

```bash
npm test                 # 66 automated tests (no Ollama needed: it is stubbed)
npm run test:coverage    # tests with coverage
npm run lint             # ESLint static analysis
npm run build            # syntax check of every file + database migrations
npm run audit            # dependency vulnerabilities
npm run ci               # everything above, exactly as GitHub Actions runs it
```

| Measure | Result |
|---|---|
| Automated tests | **66 / 66 passing** (API, UI, component, 3D engine, unit) |
| Line / branch / function coverage | **91.4% / 82.2% / 79.7%** on files loaded by the tests |
| ESLint | **0 errors**, 55 warnings (mostly the 3D engine, tracked as technical debt) |
| `npm audit` | **0 vulnerabilities** |

The tests start the real server with a temporary database and a scripted Ollama, so they are fast, repeatable and never touch real data.

## CI/CD

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every push and pull request:

`checkout` → `npm ci` → **build check** → **ESLint** → **tests + coverage** → **npm audit** (fails on high/critical), plus a parallel **CodeQL** security scan. Branches, reviews and the pull-request rules are in [`docs/GIT_WORKFLOW.md`](docs/GIT_WORKFLOW.md).

## Design recovery tool

```bash
npm run recover    # writes tools/design-recovery/graph.json
```

The script parses every source file (acorn) and records modules, dependencies and function calls. The package, class, dependency and call-graph diagrams in the project report were generated from this data, so they show what the code really does.

## Project status and roadmap

- [x] Accounts, projects, seven-stage state machine, Boss approval gates
- [x] Ollama integration with honest connection states and model management
- [x] Faryal: requirement chat, structured document, review, versions, instant template
- [x] Aliyan: **Quick Build** with sandboxed preview, versions and change requests
- [x] 3D virtual office, live dashboard, event feed
- [x] Tests, static analysis, CI/CD, security audit
- [ ] AI employees for stages 2, 3, 5, 6, 7 (architecture, design, QA, security, delivery)
- [ ] Real Git, build and deployment behind the Pipelines view
- [ ] Split the 3D engine into smaller modules; move route orchestration into services
- [ ] Persistent login rate limiting, account lockout, secure-cookie default for network use
- [ ] End-to-end browser tests (Playwright) and mutation testing

## Troubleshooting

| Problem | What to do |
|---|---|
| **Ollama shows “disconnected”** | Start the Ollama app, then press **Check again** in Model Manager. Make sure `OLLAMA_URL` is right. |
| **Replies are very slow** | Normal without a GPU. Use a smaller model (`llama3.2:3b`), or use **Quick: send to Boss** for requirements. The Quick Build runs in the background and can take several minutes on a CPU. |
| **“Did not finish a complete web page”** | The model was cut off. Press **Build website** again or choose a stronger model. Nothing incomplete is ever saved. |
| **Port 3000 is busy** | Set another port: `PORT=3100 npm start` (Windows: `set PORT=3100` first). |
| **Need a backup** | `npm run backup` copies the database; automatic backups are kept in `data/backups`. |

## Contributing

1. Create a branch: `feature/<topic>`, `fix/<topic>` or `refactor/<topic>`.
2. Make small commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `ci:`).
3. Run `npm run ci` locally.
4. Open a pull request using the template; another member reviews it and uses the secure-review checklist.

Details: [`docs/GIT_WORKFLOW.md`](docs/GIT_WORKFLOW.md) · design notes: [`docs/DESIGN.md`](docs/DESIGN.md) · older engineering notes: [`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md).

## Team and course context

Semester project of the **Department of Software Engineering, NASTP Institute of Information Technology (NIIT), Lahore**, for the courses **Software Construction and Development (SCD)** and **Software Quality Engineering (SQE)**.

| Member | Roll No. |
|---|---|
| Aliyan Khan | 032 |
| Farwa | 038 |
| Fatima | ________ |

Academic project. No open-source license has been applied yet; add a `LICENSE` file before publishing it for reuse.
