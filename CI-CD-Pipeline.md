# CI/CD Pipeline

> **GitHub Actions** — lint, test, build, size check, release

---

## Workflows

```
.github/workflows/
├── ci.yml        ← Quality gates (every push/PR)
├── release.yml   ← npm publish (main branch only)
├── docs.yml      ← VitePress deployment
└── bench.yml     ← Performance benchmarks (PRs only)
```

## CI Workflow (`ci.yml`)

Triggered on every push to `main` and every pull request.

### Job Graph

```
quality ──┬── test-unit ──┬── bench (PRs only)
          ├── test-browser │
          └── size ────────┘
```

### Jobs

| Job | What It Does | Depends On |
|-----|-------------|------------|
| `quality` | `biome check` + `tsc --noEmit` + `tsgo --noEmit` + `build` + `publint` | — |
| `test-unit` | Unit tests + coverage upload to Codecov | `quality` |
| `test-browser` | Browser tests × 3 engines (Chromium, Firefox, WebKit) | `quality` |
| `size` | Bundle size check + comparison comment | `quality` |
| `bench` | Performance benchmarks (PRs only) | `test-unit` + `test-browser` |

### Quality Job Detail

```yaml
steps:
  - npm ci
  - npm run lint           # Biome 2.4.5
  - npm run typecheck      # TypeScript 6
  - npm run typecheck:ts7  # TypeScript 7 native
  - npm run build          # tsdown (Rolldown)
  - npx publint            # Package export validation
```

## Release Workflow (`release.yml`)

Triggered on push to `main` only.

```yaml
steps:
  - npm ci
  - npm run build
  - npm run test -- --project unit
  - npm run size
  - changesets/action@v1
    - publish: npx changeset publish --provenance
    - version: npx changeset version
```

### npm Provenance

Published with `--provenance` flag, which:
- Links the npm package to this GitHub repo
- Provides a signed SLSA provenance attestation
- Shows a "Published from GitHub Actions" badge on npm

### Required Secrets

| Secret | Purpose |
|--------|---------|
| `GITHUB_TOKEN` | Changesets PR creation |
| `NPM_TOKEN` | npm publish |

## Changeset Flow

```
1. Developer creates PR with changes
2. Developer runs: npx changeset
3. Changeset file added to .changeset/
4. PR merged to main
5. Release workflow runs
6. changesets/action creates "Version Packages" PR
7. When that PR is merged → npm publish
```

## Bench Workflow

PRs get benchmark comparison comments showing performance delta vs main:

```yaml
# Runs only on PRs
if: github.event_name == 'pull_request'
```
