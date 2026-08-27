# Release Process

> **Changesets + GitHub Actions + npm provenance**

---

## Overview

```
Developer creates changeset → PR merged → changeset version bumps package.json + CHANGELOG
→ v* tag pushed → release.yml gates → npm publish --provenance
```

## Creating a Changeset

After making user-facing changes:

```bash
npx changeset
```

This prompts you to:
1. Select which packages changed (just this one)
2. Choose semver bump type (patch/minor/major)
3. Write a summary of the change

A changeset file is created in `.changeset/`:

```markdown
---
"@crimson_dev/use-resize-observer": minor
---

Add device-pixel-content-box support for HiDPI canvas rendering
```

## Versioning Strategy

| Change Type | Semver | Example |
|-------------|--------|---------|
| Bug fix | Patch (`0.1.1`) | Fix stale closure in callback |
| New feature | Minor (`0.2.0`) | Add `onResize` callback |
| Breaking change | Major (`1.0.0`) | Drop React 18 support |

## Tag-Driven Release

Releases are triggered by pushing a `v*` tag. The `release.yml` workflow then runs the full gate before publishing:

1. `npm audit --omit=dev` — security gate
2. `npm run build` — build all entries
3. `npm run test -- --project unit` — unit tests
4. `npm run size` — bundle size limits
5. `npx publint` — package export validation
6. `npm pack --dry-run` — file inclusion check
7. `npm publish --provenance --access public`

## Release Steps

```bash
# 1. Bump version + changelog from accumulated changesets
npm run version        # runs: changeset version

# 2. Review CHANGELOG.md and package.json, update docs/wiki versions
#    (full checklist lives in CONTRIBUTING.md)

# 3. Commit, tag, push — the tag triggers the release workflow
git commit -am "feat: release vX.Y.Z — <summary>"
git tag vX.Y.Z && git push origin main vX.Y.Z

# 4. Watch the workflow and create the GitHub release
gh run watch
gh release create vX.Y.Z --generate-notes
```

## npm Provenance

The `--provenance` flag links the published package to its source:
- Verifiable build from this GitHub repo
- SLSA Build L2 attestation
- "Published from GitHub Actions" badge on npm
