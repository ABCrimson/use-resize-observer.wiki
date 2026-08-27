# CI/CD Pipeline

> **GitHub Actions** — lint, test, build, size check, release

---

## Workflows

```
.github/workflows/
├── ci.yml        ← Quality gates (pushes to main/release/*, every PR)
├── release.yml   ← npm publish (v* tag pushes)
├── docs.yml      ← VitePress deployment + Lighthouse audit
└── bench.yml     ← Performance benchmarks (pushes to main + PRs)
```

## CI Workflow (`ci.yml`)

Triggered on pushes to `main` / `release/*` branches and on every pull request.

### Job Graph

```
quality ──┬── test-unit (3 OS)
          ├── test-browser (3 engines)
          └── size

audit  (independent)
socket (PRs only, independent)
```

### Jobs

| Job | What It Does | Depends On |
|-----|-------------|------------|
| `quality` | `biome check` + `tsc --noEmit` + `tsgo --noEmit` + `build` + `publint` — on ubuntu, windows, and macos | — |
| `test-unit` | `--project unit` tests + coverage — on ubuntu, windows, and macos; Codecov upload on ubuntu PRs | `quality` |
| `test-browser` | Browser tests × 3 engines (Chromium, Firefox, WebKit) | `quality` |
| `size` | Bundle size check; comparison comment on PRs via `size-limit-action` | `quality` |
| `audit` | `npm audit --omit=dev` security gate | — |
| `socket` | Socket Security supply-chain scan (PRs only) | — |

### Quality Job Detail

```yaml
steps:
  - npm ci
  - npm run lint                       # Biome 2.5.10
  - npm run typecheck                  # TypeScript 6 (tsc)
  - npx tsgo --noEmit --skipLibCheck   # TypeScript 7 native preview
  - npm run build                      # tsdown (Rolldown)
  - npx publint                        # Package export validation
```

## Release Workflow (`release.yml`)

Triggered by pushing a `v*` tag.

```yaml
steps:
  - npm ci
  - npm audit --omit=dev        # security gate
  - npm run build
  - npm run test -- --project unit
  - npm run size
  - npx publint
  - npm pack --dry-run          # verify file inclusions
  - npm publish --provenance --access public
```

### npm Provenance

Published with `--provenance` flag, which:
- Links the npm package to this GitHub repo
- Provides a signed SLSA provenance attestation
- Shows a "Published from GitHub Actions" badge on npm

### Required Secrets

| Secret | Purpose |
|--------|---------|
| `NPM_TOKEN` | npm publish (`NODE_AUTH_TOKEN`) |
| `GITHUB_TOKEN` | Size comparison comments, Socket scan, bench comments (provided automatically) |

## Release Flow

```
1. Developer creates PR with changes + a changeset (npx changeset)
2. PR merged to main
3. Maintainer runs: npm run version   (changeset version → bumps package.json + CHANGELOG.md)
4. Maintainer tags: git tag vX.Y.Z && git push origin main vX.Y.Z
5. Tag push triggers release.yml → gates → npm publish --provenance
```

See [[Release Process]] for the complete checklist.

## Bench Workflow (`bench.yml`)

Runs `npm run bench` on pushes to `main` and on PRs, uploading `bench/results/` as an artifact. PRs additionally get a benchmark results comment (ops/sec, mean time, margin) posted via `actions/github-script`.

## Docs Workflow (`docs.yml`)

On pushes to `main` touching `docs/**` or `src/**` (or manual dispatch): builds the VitePress site, deploys to GitHub Pages, then runs a Lighthouse CI audit against the live URLs with the budget in `.github/lighthouse-budget.json`.
