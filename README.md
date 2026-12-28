# AuthStack

**A full-stack identity and access management system with session security, MFA, and OAuth flows.**

AuthStack provides account registration, verification, authentication, session lifecycle management, and role-aware authorization through a React client and an Express API. The project focuses on security-sensitive identity workflows and their supporting infrastructure.

**Live application:** https://auth-stack-client.vercel.app  
**Repository:** https://github.com/Shivraj098/AuthStack

## Capabilities

- Email/password registration, verification, login, logout, and password recovery.
- Access and refresh token handling with refresh-token rotation.
- Google and GitHub OAuth integration.
- TOTP multi-factor authentication and backup codes.
- Role-based access control for users, moderators, and administrators.
- Account activity and audit logging.
- Administrative user and role management.
- API documentation through Swagger UI.
- Request identifiers, structured logging, health checks, and graceful shutdown.

The repository contains these workflows, but feature presence alone does not establish that every security edge case or production configuration has been independently audited.

## Architecture

The codebase is an npm-workspaces monorepo containing a React/Vite client and a TypeScript/Express server.

```mermaid
flowchart TD
  Browser --> Client[React client]
  Client --> API[Express API]
  API --> Middleware[Security, request ID, validation and rate limits]
  Middleware --> Routes[Auth, OAuth, account, MFA and admin routes]
  Routes --> Services[Application services]
  Services --> Prisma[Prisma ORM]
  Prisma --> Postgres[(PostgreSQL)]
  Services --> Redis[(Redis state and rate limiting)]
  Services --> Email[Resend]
  Services --> OAuth[Google and GitHub OAuth]
```

### Data model

The Prisma schema separates users, roles, role assignments, refresh tokens, email verification tokens, password reset tokens, OAuth accounts, MFA secrets, backup codes, and audit events. Token records are associated with users and carry expiry/revocation or use timestamps where applicable.

### Engineering decisions

- **Separate browser and API workspaces.** The client and server can be built and type-checked independently while sharing one root dependency install.
- **Persist token lifecycle state.** Refresh-token and recovery-token records allow server-side revocation and expiry checks rather than relying solely on stateless access tokens.
- **Explicit identity records.** OAuth identities, MFA configuration, and role assignments are represented separately from the user account.
- **Infrastructure-aware startup.** Redis and PostgreSQL are connected before route modules initialize rate limiters; the server includes health checks and graceful shutdown.

## Technology

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, React Router 7, TanStack Query |
| Backend | Node.js, Express 5, TypeScript |
| Data | PostgreSQL, Prisma 7, Redis 5 |
| Identity | JWT, bcrypt, Google/GitHub OAuth, TOTP |
| Email and docs | Resend, Swagger |
| Quality | Vitest, Supertest, ESLint, TypeScript, GitHub Actions |

## Getting started

### Requirements

- Node.js 22
- npm
- Docker with Docker Compose
- OAuth credentials for testing Google/GitHub login
- Resend credentials for real email delivery

### Install

```bash
git clone https://github.com/Shivraj098/AuthStack.git
cd AuthStack
npm ci
cp .env.example .env
docker compose up -d
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required values in `.env`, including `DATABASE_URL`, `REDIS_URL`, JWT secrets, `CLIENT_URL`, and email/OAuth credentials as needed. Apply migrations from the server workspace:

```bash
cd server
npx prisma migrate dev
cd ..
npm run dev:server
```

In a second terminal, start the client:

```bash
npm run dev:client
```

The client defaults to http://localhost:5173. The API defaults to port 3000 unless configured otherwise. Swagger UI is exposed at `/api/docs` on the API.

### Quality checks

```bash
npm run typecheck --workspace=server
npm run typecheck --workspace=client
npm run lint
npm run test:coverage --workspace=server
npm run build --workspace=server
npm run build --workspace=client
```

The CI workflow provisions PostgreSQL and Redis services and runs type checks, linting, server tests, and client/server builds.

## Repository layout

```text
client/                 React/Vite application
server/prisma/          Prisma schema, migration history and seed
server/src/config/      Database, Redis, environment and Swagger setup
server/src/controllers/ HTTP request handlers
server/src/middleware/  Security, request tracing, logging and error handling
server/src/routes/      Auth, OAuth, account, MFA and admin endpoints
server/src/services/    Domain and integration workflows
server/tests/           Unit and integration tests
.github/workflows/      CI workflow
```

## Deployment

The frontend deployment is listed at https://auth-stack-client.vercel.app. The repository also contains Docker Compose configuration for local development and production. Confirm the API deployment URL, environment variables, OAuth callback URLs, and mail sender settings before relying on end-to-end production authentication.

## Security note

This repository is an engineering project, not a security certification. Review token storage, cookie settings, secret rotation, OAuth callback validation, MFA recovery, rate-limit behavior, and operational monitoring before using it for real accounts.

## License

No explicit license file is present in the repository.
