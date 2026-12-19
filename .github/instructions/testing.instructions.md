---
applyTo: "src/**/*.test.ts"
---

# Jest Testing Rules (ESM + TypeScript)

- Keep unit tests fast and isolated under `npm test` (run cross-platform with `node --experimental-vm-modules node_modules/jest/bin/jest.js`).
- Import test globals explicitly from `@jest/globals` (`describe`, `it`, `expect`, `jest`, `beforeEach`) under ESM.
- Mock `PrismaClient` using `jest-mock-extended` (`mockDeep`, `mockReset`, `DeepMockProxy`) as recommended for Prisma ORM v7.
- Mock the Socket.io emitter and assert `poll:updated` is emitted only after transaction resolution (never when the transaction rejects).
- Cover all business rules (RN1–RN10), lazy status transitions, ownership checks (`createdBy`), percentage edge cases (0 votes, ties, rounding), and `pt-BR` / `en-US` error translation.
- Place optional PostgreSQL/Docker integration tests in a separate suite (`npm run test:integration`) using `fastify.inject()`.
- Never remove or weaken domain validations solely to raise coverage.