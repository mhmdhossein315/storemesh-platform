# StoreMesh Platform (Monorepo)

StoreMesh is a multi-site warehouse, cold-chain, and production traceability platform for food processing operations (**Iran**, **Dubai**, **Rome**).

> **Branch (`feat/ui-modularization`):** Modularized Classic UI powered by `packages/ui-core/` + 12 operational features (without the React Figma Production UI).

## Monorepo Structure

- `apps/site-server/`: Transactional site server (domain rules, auth, audit, outbox, PostgreSQL & JSON repositories)
- `apps/cloud/`: Cross-site event aggregator and reporting service
- `apps/web/`: Management and operational web console (RTL)
- `apps/terminal/`: Factory floor terminal UI + TCP scale/printer drivers
- `apps/pda/`: Installable offline-capable PWA for Android industrial PDAs
- `packages/ui-core/`: Shared modular UI helpers (`http`, `format`, `nav`, `dialog`, `widgets`, `workflows`, etc.) synced to clients
- `apps/figma-make-ui/`: Optional interactive 13-station UI/UX prototype (React + Tailwind + Vite)
- `packages/contracts/`: OpenAPI 3.1 contracts (`storemesh.yaml`, `storemesh-cloud.yaml`) and route parity tests
- `infrastructure/`: Docker Compose topology, Prometheus monitoring, and automated backup scripts
- `e2e/`: End-to-end operational acceptance tests
- `docs/`: Architecture specs, Fix Requests, audit reports, and operational guides

## Prerequisites

- **Local Run:** Node.js `>= 20` (and `npm`)
- **Production / Staging Run:** Docker Engine / Docker Desktop with Docker Compose

## Quick Start (Local — Windows / macOS / Linux, no Docker needed)

1. Clone this branch:
   ```bash
   git clone -b feat/ui-modularization https://github.com/mhmdhossein315/storemesh-platform.git
   cd storemesh-platform
   ```
2. Seed demo master data & operational state into `data/`:
   ```bash
   node seed-all-data.mjs
   ```
3. Start all services (automatically installs `apps/site-server` and `apps/cloud` dependencies on first run if missing):
   ```bash
   node launcher.mjs
   ```

### Service URLs
- **Web Management Console:** `http://localhost:8080`
- **Station Terminal UI:** `http://localhost:8081`
- **PDA Handheld PWA:** `http://localhost:8082`
- **Iran Site API Health:** `http://localhost:3000/health`
- **Cloud Aggregator API Health:** `http://localhost:4000/health`
- *(Optional)* **Figma Make Prototype:** `http://localhost:8443` (enabled if `cd apps/figma-make-ui && npm install` is run first)

### Demo Login Credentials
- **Admin (Web Console):** username `admin` / password `storemesh-demo`
- **Operator (Terminal & PDA):** username `operator` / password `operator-demo`

## Quick Start (Docker Compose + PostgreSQL 17)

```bash
cd infrastructure
cp .env.example .env
# Edit .env and replace all "replace-*" placeholder secrets with strong values
docker compose --env-file .env up -d --build
docker compose ps
```

## Documentation

- [Changes & Modularization Report (Persian)](./docs/changes-report.md)
- [Architecture & Storage Overview](./docs/architecture.md)
- [Domain Rules & Hardware Gates](./docs/domain-rules.md)
- [Deployment & Local Run Guide](./docs/deployment-guide.md)
- [Technical Audit Report (2026-11-26)](./docs/technical-audit-2026-11-26.md)
- [Prioritized Roadmap & Go/No-Go Checklist](./docs/roadmap.md)
- [Engineering & Agent Rules](./AGENTS.md)
- [UI/Backend Change Control](./docs/ui-backend-change-control.md)
