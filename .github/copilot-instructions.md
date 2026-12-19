# Project Context: My Poll API

Real-time polling REST + WebSocket API built as the custom backend for the My Poll frontend (`https://my-poll-b9694.web.app`, integrated in a separate frontend branch).

## Tech Stack
- **Runtime & Language:** Node.js (ESM: `"type": "module"`), TypeScript (`strict: true`, zero `any`).
- **HTTP & Docs:** Fastify v5 + `@fastify/swagger` + `@scalar/fastify-api-reference` (`routePrefix: '/reference'`).
- **Validation:** `fastify-type-provider-zod` + Zod v4 (`zod/v4`).
- **Auth:** Firebase Admin SDK (`firebase-admin/auth` — `getAuth().verifyIdToken()`). Authenticate via `Authorization: Bearer <idToken>` and derive `userId` strictly from the verified token `uid` (never trust a client-sent `userId`). Keep Firebase service account credentials in env vars only.
- **Database & ORM:** PostgreSQL (Docker Compose locally) + **Prisma ORM v7** (`prisma@prev` in devDependencies, `@prisma/client@7`, `@prisma/adapter-pg`, `pg`, `dotenv`). Do NOT upgrade to Prisma 8 RC.
- **Realtime:** `socket.io` attached directly to `fastify.server` via a custom Fastify plugin (`preClose` disconnects sockets; `onClose` closes the Socket.io server). Do NOT install `ducktors/fastify-socket.io`.
- **i18n:** `pt-BR` (default fallback) and `en-US`. Resolve from `?lang=` query param first (optional override), then `Accept-Language` header. Translate user-facing messages and Zod validation errors (leveraging Zod v4 `ptBR` / `en` locales), while keeping enum values and error codes canonical (`NOT_STARTED`, `STARTED`, `IN_PROGRESS`, `FINISHED`, `POLL_ALREADY_STARTED`, etc.).
- **Deployment:** Railway (`host: '0.0.0.0'`, `port: env.PORT`). Avoid `node-cron` or background `setInterval` DB polling so Railway Free services can sleep when idle.

## Architecture & Conventions
- Organize code under `src/`:
  - `src/config/` — Zod env loader, Prisma client singleton, Firebase Admin init, i18n resolver.
  - `src/plugins/` — Fastify plugins (CORS, Swagger, Scalar, Socket.io, Auth hook, global error handler).
  - `src/modules/polls/` — `polls.routes.ts`, `polls.schemas.ts`, `polls.service.ts`, `polls.repository.ts`, `polls.types.ts`.
  - `src/modules/votes/` — atomic vote transaction logic and post-commit Socket.io emission.
  - `src/locales/` — `pt-BR.ts` and `en-US.ts` dictionaries.
  - `src/shared/` — domain errors, pure `resolvePollStatus(poll, now)` helper, percentage calculator.
- Register `@fastify/swagger` with `jsonSchemaTransform` and `jsonSchemaTransformObject` from `fastify-type-provider-zod` before routes, then register `@scalar/fastify-api-reference` at `/reference`.
- Apply `.withTypeProvider<ZodTypeProvider>()` inside every Fastify route scope.
- Map Zod errors via `hasZodFastifySchemaValidationErrors(err)` in the global error handler and return localized HTTP `400` responses.
- Allow CORS origins via `CORS_ORIGIN` env var (local Vite dev + production Hosting origin).
- Use strict TypeScript: zero `any`, avoid unsafe `as` casts and non-null assertions (`!`) on external input.
- Use English Conventional Commits (`feat:`, `fix:`, `test:`, `chore:`, `docs:`).

## API Parity with My Poll Frontend
- `GET /polls`: support `scope` (`all` | `mine` | `voted`), `status`, `search` (case-insensitive title filter), `sort` (`asc` | `desc`), `page` (default `1`), `limit` (default `10`).
  - `scope=mine` and `scope=voted` require valid Firebase Auth.
  - Sort by `createdAt` for `all`/`mine`, and by `votedAt` for `voted`.
- `POST /polls` (auth): creates a poll tied to `createdBy = uid` with any number of options (>= 3).
- `GET /polls/:id`: returns poll details, options, `status`, and computed `isVotingEnabled`.
- `GET /polls/:id/results`: returns vote count and percentage per option (avoid division by zero when totalVotes = 0) and `totalVotes`.
- `PATCH /polls/:id/status` (auth, owner only `createdBy === uid`): allows manual status changes.
- `PATCH /polls/:id/options` and `DELETE /polls/:id/options/:optionId` (auth, owner only): strictly enforce RN9 (`409 Conflict` once started).
- `POST /polls/:id/votes` (auth): casts a vote atomically inside `prisma.$transaction(...)`.

## Domain Rules & Lazy Lifecycle
- **RN1–RN3:** Non-empty `title`, valid `startDate`, valid `endDate`.
- **RN4:** Canonical `status` enum: `NOT_STARTED` | `STARTED` | `IN_PROGRESS` | `FINISHED`.
- **RN5:** Minimum 3 options on creation (no upper limit — RF5).
- **RN6:** `endDate > startDate`.
- **RN7:** At most 1 vote per user per poll (`@@unique([pollId, userId])` in PostgreSQL + transaction).
- **RN8:** Votes accepted only when `now >= startDate && now <= endDate` and effective status is active (`STARTED` or `IN_PROGRESS`).
- **RN9:** Reject option edits/removals with `409 Conflict` once `status !== 'NOT_STARTED'` or `now >= startDate`.
- **RN10:** Always expose computed `isVotingEnabled: boolean` in poll responses.
- **Lazy Update:** On reads and votes, run pure `resolvePollStatus(poll, now)` (`NOT_STARTED` -> `STARTED` when `now >= startDate`; any -> `FINISHED` when `now > endDate`). Persist when diverged. On the first vote inside the transaction, transition `STARTED` -> `IN_PROGRESS`.
- Emit Socket.io `poll:updated` to room `poll:<pollId>` **only after** the database transaction commits.