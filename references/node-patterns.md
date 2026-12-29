# Node.js / TypeScript Patterns

**Medium** coverage of Node.js/JavaScript/TypeScript projects.

## Contents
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
- **yarn**: `yarn.lock` (Classic v1) or `.yarnrc.yml` (Berry v2+)
- **pnpm**: `pnpm-lock.yaml` + `pnpm-workspace.yaml` for monorepos
- **bun**: `bun.lock` (text; binary `bun.lockb` in older projects)

### Monorepo
- **pnpm workspaces**: `pnpm-workspace.yaml` + `packages/*` paths
- **Yarn workspaces**: `workspaces` in package.json
- **Nx**: `nx.json` + `project.json` per project
- **Turborepo**: `turbo.json` (modern, cache-focused)
- **Lerna**: `lerna.json` (legacy but still used)
- **Rush**: `rush.json` (Microsoft, enterprise)

Typical monorepo layout:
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
| `package.json` with `"engines.node": ">=20"` | Node.js |
| `bun.lock` / `bun.lockb` or scripts that use `bun run` | **Bun** (alternative runtime) |
| `deno.json` / `deno.lock` | **Deno** (no package.json) |

---

## Frontend frameworks

### React
- Detection: `react` in deps + `*.tsx` / `*.jsx` files
- Routing: react-router, TanStack Router
- State: Redux (legacy), Zustand, Jotai, TanStack Query (server state)

#### TanStack Router (file-based)
If the project uses TanStack Router in file-based mode:
- Detection: `@tanstack/react-router` in deps + `@tanstack/router-plugin` in `vite.config.ts`
- Routes are defined in `src/routes/` as `.tsx` files with a naming convention: `src/routes/index.tsx` → `/`, `src/routes/users/$id.tsx` → `/users/:id`
- **`src/routeTree.gen.ts`** → **AUTO-GENERATED** file, from `tsr generate` or the Vite plugin. **Do NOT edit it by hand.**
- The router is typed end-to-end: `useParams()`, `useSearch()` are type-safe
- Document it in topic 8 NOT touch: "`routeTree.gen.ts`: regenerated automatically by the TanStack Router plugin"

### Next.js
- Detection: `next.config.js` / `.mjs` / `.ts` + `pages/` or `app/`
- App Router (Next 13+): `app/` with `page.tsx`, `layout.tsx`, `route.ts`
- Pages Router (legacy): `pages/` with file-based routing
- Server Actions: `"use server"` directive
- Server Components vs Client Components: `"use client"` directive

Typical App Router structure:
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
- Vue 3 Composition API now the standard
- Nuxt: `nuxt.config.ts` + `pages/` + `components/`
- State: Pinia (Vuex deprecated)

### Svelte / SvelteKit
- `svelte.config.js` + `src/routes/`
- File-based routing as in Next

### Angular
- `angular.json` + modules/components/services structure
- Standalone components (Angular 14+) or NgModule

### Astro
- `astro.config.mjs`
- Multi-framework (can embed React/Vue/Svelte)
- Static-first, islands architecture

### Build tools
- **Vite**: `vite.config.ts` (modern default)
- **Webpack**: `webpack.config.js` (legacy but still common)
- **esbuild**: used as an internal bundler or standalone
- **Turbopack**: Next.js default (Vercel)
- **Rspack**: Rust-based Webpack replacement

---

## Backend frameworks

### Express (legacy but ubiquitous)
- `import express from 'express'` / `require('express')`
- Routes: `app.get/post/use(...)`
- Middleware chain
- Pattern: often "spaghetti" with no explicit structure

### Fastify
- More performant alternative to Express
- Schema-based validation (JSON Schema)

### NestJS (Angular-style backend)
- `nest-cli.json` + modules/controllers/providers/services structure
- Decorators: `@Controller`, `@Get`, `@Injectable`, `@Module`
- Built-in DI container
- Pattern: TypeORM or Prisma common, GraphQL via `@nestjs/graphql`

Typical structure:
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
- `prisma/schema.prisma` (declarative schema)
- `prisma generate` generates the TS client
- `prisma migrate` for migrations
- Async by default

### Drizzle ORM
- TypeScript-first, SQL-like
- `drizzle.config.ts` + schema in TS
- Migrations via `drizzle-kit`

### TypeORM
- Decorator-based (NestJS default)
- Entities with `@Entity`, `@Column`
- Active Record or Data Mapper pattern

### Sequelize
- More legacy, callback or promise-based

### Mongoose (MongoDB)
- Schema + Model pattern

### Knex.js
- Query builder (no full ORM)
- Often used with Objection.js as the ORM layer

---

## Testing

### Frameworks
- **Vitest** (modern, Vite-based): `vitest.config.ts`
- **Jest** (ubiquitous): `jest.config.js`
- **Mocha + Chai** (legacy)
- **Node:test** (built-in from Node 18+): `node --test`
- **Bun:test** (Bun built-in)

### E2E
- **Playwright** (modern, Microsoft)
- **Cypress** (popular)
- **Puppeteer** (lower level, browser automation)
- **WebdriverIO**

### Test layout
- `__tests__/` folders
- `*.test.ts` / `*.spec.ts` next to the source
- Snapshot tests, mocking

---

## Linting / formatting

### ESLint (de facto)
- `.eslintrc.json` / `eslint.config.js` (flat config v9+)
- Plugin: `@typescript-eslint`, `eslint-plugin-react`, `eslint-plugin-next`

### Prettier
- `.prettierrc` / `prettier.config.js`
- Auto-format

### Biome (modern, replaces ESLint+Prettier)
- `biome.json`
- Rust-based, fast, growing since 2024

### TypeScript
- `tsconfig.json`
- `strict: true` recommended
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
- **Recoil** (Meta; check whether the project still maintains it)
- **MobX** (observables)

### API client patterns
- **Axios** (HTTP client, legacy)
- Native **fetch** (modern)
- **ky** (modern fetch wrapper)
- **tRPC** (end-to-end type safety client-server)
- **`@hey-api/openapi-ts`** (codegen from the OpenAPI spec → typed TS client)

#### @hey-api/openapi-ts (OpenAPI codegen)
Pattern used in full-stack templates (FastAPI + React, Swagger-first):
- Detection: `@hey-api/openapi-ts` in devDeps, `openapi-ts.config.ts` or a `generate-client` script in package.json
- From `openapi.json` (or the backend's `/openapi.json` endpoint) it generates a TS client in `src/client/`
- The files in `src/client/` are **AUTO-GENERATED** — **do NOT edit them by hand**
- The workflow is: change the backend API → `npm run generate-client` → commit the updated client
- Document it in topic 8 NOT touch: "`src/client/`: generated by `@hey-api/openapi-ts`, change it only by re-running the generator"

### Forms
- **React Hook Form** (uncontrolled, performant)
- **Formik** (controlled, legacy)
- **TanStack Form** (modern)
- Validation: **Zod**, **Yup**, **Valibot**

### Styling
- **Tailwind CSS** (utility-first, dominant since 2024)
- **CSS Modules**
- **styled-components** / **Emotion** (CSS-in-JS, declining)
- **shadcn/ui** (component library on top of Tailwind)
- **Radix UI**, **Headless UI** (primitives)

### Real-time
- **Socket.io** (WebSocket abstraction)
- Native **WebSocket**
- **Server-Sent Events (SSE)**

### Schema validation
- **Zod**: type-safe schemas runtime
- **Yup**: schema validation legacy
- **Joi**: Hapi ecosystem
- **Valibot**: lighter Zod alternative

### Env management
- **dotenv** + `.env`
- **t3-env** / **@t3-oss/env-nextjs**: type-safe env vars
- Next.js: `process.env.NEXT_PUBLIC_*` for the client side

### Common antipatterns
- `any` overuse in TypeScript
- Mixing CommonJS + ESM without clarity
- `node_modules` committed
- Secrets in `.env.local` committed
- useEffect overuse / dependency array drift
