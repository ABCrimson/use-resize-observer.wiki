# Contributing Guide

> **Development setup, PR process, and conventions**

---

## Prerequisites

- **Node.js 25+** — [install via nvm](https://github.com/nvm-sh/nvm)
- **npm 11+** — ships with Node 25

## Setup

```bash
git clone https://github.com/ABCrimson/use-resize-observer.git
cd use-resize-observer
npm install --legacy-peer-deps
```

> `--legacy-peer-deps` is needed because `@testing-library/react` expects stable React, but we use a canary build.

## Development Commands

| Command | What It Does |
|---------|-------------|
| `npm run build` | Build with tsdown |
| `npm run dev` | Build in watch mode |
| `npm run lint` | Biome check |
| `npm run format` | Biome auto-fix |
| `npm run typecheck` | TypeScript 6 check |
| `npm run typecheck:ts7` | TypeScript 7 native check |
| `npm test -- --project unit` | Run unit tests |
| `npm run test:browser` | Run browser tests |
| `npm run test:coverage` | Coverage report |
| `npm run size` | Bundle size check |
| `npm run bench` | Run benchmarks |
| `npm run docs:dev` | Start docs dev server |

## PR Process

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Make changes
4. Add a changeset: `npx changeset`
5. Ensure all checks pass:
   ```bash
   npm run lint && npm run typecheck && npm test -- --project unit && npm run size
   ```
6. Push and open a PR

## Commit Messages

[Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add border-box support
fix: correct DPR calculation in Worker mode
docs: update SSR guide
perf: optimize pool observe throughput
test: add Shadow DOM integration test
chore: update TypeScript to 6.0.1
```

## Code Style

- **Biome 2.4.5** — sole linter and formatter (no ESLint, no Prettier)
- **TypeScript 6 strict** — `isolatedDeclarations`, `erasableSyntaxOnly`
- **ESM only** — all imports use `.js` extension
- **ES2026** — prefer `using`, `Promise.try()`, `Symbol.dispose`
- **No `enum`** — use `as const` objects
- **No parameter properties** — explicit field + constructor assignment
- **`import type`** for type-only imports

## Pre-Commit Hook

The `simple-git-hooks` pre-commit hook runs:

```bash
npx @biomejs/biome check --staged
```

If formatting is wrong, the commit is rejected. Fix with `npm run format`.
