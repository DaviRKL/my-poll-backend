---
applyTo: "prisma/**"
---

# Prisma ORM v7 Rules

- Keep `prisma.config.ts` at the project root using `import 'dotenv/config'` and `defineConfig` / `env` from `prisma/config`, pointing `schema` to `prisma/schema.prisma`, `migrations.path` to `prisma/migrations`, and `datasource.url` to `env('DATABASE_URL')`.
- Use `provider = "prisma-client"` and `output = "../generated/prisma"` in `generator client` (do not use legacy `prisma-client-js`).
- Always instantiate `PrismaClient` with the PostgreSQL driver adapter (`PrismaPg` from `@prisma/adapter-pg`). Calling `new PrismaClient()` without an adapter throws in Prisma 7.
- Model `Vote` with a composite unique constraint `@@unique([pollId, userId])` and foreign keys to `Poll` and `PollOption`.
- Use explicit `.js` extensions when importing generated Prisma client files in ESM TypeScript (`../generated/prisma/client.js`).
- Use `npx prisma migrate dev` locally and `npx prisma migrate deploy` for Railway production deployments.