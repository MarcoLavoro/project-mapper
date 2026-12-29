# Node.js / TypeScript Patterns

Coverage **medium** per progetti Node.js/JavaScript/TypeScript.

## Indice
1. [Package manager & monorepo](#package-manager--monorepo)
2. [Runtime detection](#runtime-detection)
3. [Frontend frameworks](#frontend-frameworks)
4. [Backend frameworks](#backend-frameworks)
5. [ORM / database](#orm--database)
6. [Testing](#testing)
7. [Linting / formatting](#linting--formatting)
8. [Common patterns](#common-patterns)

---

## Package manager & monorepo

### Package managers
- **npm**: `package-lock.json`
- **yarn**: `yarn.lock` (Classic v1) o `.yarnrc.yml` (Berry v2+)
- **pnpm**: `pnpm-lock.yaml` + `pnpm-workspace.yaml` per monorepo
- **bun**: `bun.lock` (testuale; `bun.lockb` binario nei progetti più vecchi)

### Monorepo
- **pnpm workspaces**: `pnpm-workspace.yaml` + `packages/*` paths
- **Yarn workspaces**: `workspaces` in package.json
- **Nx**: `nx.json` + `project.json` per project
- **Turborepo**: `turbo.json` (modern, cache-focused)
- **Lerna**: `lerna.json` (legacy ma ancora usato)
- **Rush**: `rush.json` (Microsoft, enterprise)

Layout tipico monorepo:
```
apps/
  web/         # Next.js frontend
  api/         # NestJS backend
  mobile/      # React Native
packages/
  ui/          # Shared component library
  types/       # Shared TypeScript types
  utils/       # Shared utilities
```

---

## Runtime detection

| File / config | Runtime |
|---|---|
| `package.json` con `"engines.node": ">=20"` | Node.js |
| `bun.lock` / `bun.lockb` o scripts che usano `bun run` | **Bun** (alternative runtime) |
| `deno.json` / `deno.lock` | **Deno** (no package.json) |

---

## Frontend frameworks

### React
- Detection: `react` in deps + `*.tsx` / `*.jsx` files
- Routing: react-router, TanStack Router
- State: Redux (legacy), Zustand, Jotai, TanStack Query (server state)

#### TanStack Router (file-based)
Se il progetto usa TanStack Router in modalità file-based:
- Detection: `@tanstack/react-router` in deps + `@tanstack/router-plugin` in `vite.config.ts`
- Le route sono definite in `src/routes/` come file `.tsx` con naming convention: `src/routes/index.tsx` → `/`, `src/routes/users/$id.tsx` → `/users/:id`
- **`src/routeTree.gen.ts`** → file **AUTO-GENERATO** da `tsr generate` o dal plugin Vite. **NON modificare a mano.**
- Il router è tipato end-to-end: `useParams()`, `useSearch()` sono type-safe
- Documentare in §8 NOT touch: "`routeTree.gen.ts`: rigenerato automaticamente da TanStack Router plugin"`

### Next.js
- Detection: `next.config.js` / `.mjs` / `.ts` + `pages/` o `app/`
- App Router (Next 13+): `app/` con `page.tsx`, `layout.tsx`, `route.ts`
- Pages Router (legacy): `pages/` con file-based routing
- Server Actions: `"use server"` directive
- Server Components vs Client Components: `"use client"` directive

Struttura tipica App Router:
```
app/
├── layout.tsx          # Root layout
├── page.tsx            # /
├── (group)/            # Route group (no URL impact)
├── api/
│   └── route.ts        # API endpoints
└── [param]/page.tsx    # Dynamic route
```

### Vue / Nuxt
- Vue 3 Composition API standard ora
- Nuxt: `nuxt.config.ts` + `pages/` + `components/`
- State: Pinia (Vuex deprecated)

### Svelte / SvelteKit
- `svelte.config.js` + `src/routes/`
- File-based routing tipo Next

### Angular
- `angular.json` + struttura modules/components/services
- Standalone components (Angular 14+) o NgModule

### Astro
- `astro.config.mjs`
- Multi-framework (può embeddare React/Vue/Svelte)
- Static-first, islands architecture

### Build tools
- **Vite**: `vite.config.ts` (modern default)
- **Webpack**: `webpack.config.js` (legacy ma ancora comune)
- **esbuild**: usato come bundler interno o standalone
- **Turbopack**: Next.js default (Vercel)
- **Rspack**: Rust-based Webpack replacement

---

## Backend frameworks

### Express (legacy ma ubiquo)
- `import express from 'express'` / `require('express')`
- Routes: `app.get/post/use(...)`
- Middleware chain
- Pattern: spesso "spaghetti" senza strutturazione esplicita

### Fastify
- More performant alternative a Express
- Schema-based validation (JSON Schema)

### NestJS (Angular-style backend)
- `nest-cli.json` + struttura modules/controllers/providers/services
- Decoratori: `@Controller`, `@Get`, `@Injectable`, `@Module`
- DI container nativo
- Pattern: TypeORM o Prisma comune, GraphQL via `@nestjs/graphql`

Struttura tipica:
```
src/
├── main.ts                       # Entry: NestFactory.create(AppModule)
├── app.module.ts                 # Root module
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── users.entity.ts           # TypeORM entity
│   └── dto/
│       ├── create-user.dto.ts
│       └── update-user.dto.ts
```

### Hono
- Modern, edge-runtime compatible (Cloudflare Workers, Deno, Bun)
- Express-like API

### Koa
- Express creator's successor, generator/async-based

### Hapi
- Plugin-based, less common

---

## ORM / database

### Prisma (modern, type-safe)
- `prisma/schema.prisma` (schema declarativo)
- `prisma generate` produce client TS
- `prisma migrate` per migration
- Async by default

### Drizzle ORM
- TypeScript-first, SQL-like
- `drizzle.config.ts` + schema in TS
- Migrations via `drizzle-kit`

### TypeORM
- Decoratori-based (NestJS default)
- Entities con `@Entity`, `@Column`
- Active Record o Data Mapper pattern

### Sequelize
- More legacy, callback or promise-based

### Mongoose (MongoDB)
- Schema + Model pattern

### Knex.js
- Query builder (no full ORM)
- Spesso usato con Objection.js per ORM layer

---

## Testing

### Frameworks
- **Vitest** (modern, Vite-based): `vitest.config.ts`
- **Jest** (ubiquo): `jest.config.js`
- **Mocha + Chai** (legacy)
- **Node:test** (built-in da Node 18+): `node --test`
- **Bun:test** (Bun built-in)

### E2E
- **Playwright** (modern, Microsoft)
- **Cypress** (popolare)
- **Puppeteer** (lower level, browser automation)
- **WebdriverIO**

### Test layout
- `__tests__/` cartelle
- `*.test.ts` / `*.spec.ts` accanto al sorgente
- Snapshot tests, mocking

---

## Linting / formatting

### ESLint (de facto)
- `.eslintrc.json` / `eslint.config.js` (flat config v9+)
- Plugin: `@typescript-eslint`, `eslint-plugin-react`, `eslint-plugin-next`

### Prettier
- `.prettierrc` / `prettier.config.js`
- Auto-format

### Biome (modern, sostituisce ESLint+Prettier)
- `biome.json`
- Rust-based, veloce, in espansione 2024+

### TypeScript
- `tsconfig.json`
- `strict: true` consigliato
- Path aliases: `paths` in tsconfig

### Husky + lint-staged
- Pre-commit hooks
- `.husky/` directory

---

## Common patterns

### State management (frontend)
- **Zustand** (modern, lightweight)
- **Jotai** (atomic state)
- **TanStack Query** (server state, cache, mutations)
- **Redux Toolkit** (modern Redux)
- **Recoil** (Meta; verifica se il progetto lo mantiene ancora)
- **MobX** (osservabili)

### API client patterns
- **Axios** (HTTP client, legacy)
- **fetch** nativo (modern)
- **ky** (modern fetch wrapper)
- **tRPC** (end-to-end type safety client-server)
- **`@hey-api/openapi-ts`** (codegen da OpenAPI spec → client TS tipato)

#### @hey-api/openapi-ts (OpenAPI codegen)
Pattern usato in full-stack template (FastAPI + React, Swagger-first):
- Detection: `@hey-api/openapi-ts` in devDeps, `openapi-ts.config.ts` o script `generate-client` in package.json
- Genera da `openapi.json` (o endpoint `/openapi.json` del backend) un client TS in `src/client/`
- I file in `src/client/` sono **AUTO-GENERATI** — **NON modificare a mano**
- Il workflow è: modifica API backend → `npm run generate-client` → commit il client aggiornato
- Documentare in §8 NOT touch: "`src/client/`: generato da `@hey-api/openapi-ts`, modificare solo re-runnando il generator"`

### Forms
- **React Hook Form** (uncontrolled, performant)
- **Formik** (controlled, legacy)
- **TanStack Form** (modern)
- Validation: **Zod**, **Yup**, **Valibot**

### Styling
- **Tailwind CSS** (utility-first, dominante 2024+)
- **CSS Modules**
- **styled-components** / **Emotion** (CSS-in-JS, declino)
- **shadcn/ui** (component library su Tailwind)
- **Radix UI**, **Headless UI** (primitives)

### Real-time
- **Socket.io** (WebSocket abstraction)
- **WebSocket** nativo
- **Server-Sent Events (SSE)**

### Schema validation
- **Zod**: type-safe schemas runtime
- **Yup**: schema validation legacy
- **Joi**: Hapi ecosystem
- **Valibot**: lighter Zod alternative

### Env management
- **dotenv** + `.env`
- **t3-env** / **@t3-oss/env-nextjs**: type-safe env vars
- Next.js: `process.env.NEXT_PUBLIC_*` per client-side

### Common antipatterns
- `any` overuse in TypeScript
- Mixing CommonJS + ESM senza chiarezza
- `node_modules` committed
- Secrets in `.env.local` committed
- useEffect overuse / dependency array drift
