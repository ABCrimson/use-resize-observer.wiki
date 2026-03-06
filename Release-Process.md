# Release Process

> **Changesets + GitHub Actions + npm provenance**

---

## Overview

```
Developer creates changeset → PR merged → CI creates version PR → merge → npm publish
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

## Automated Release

When changesets are merged to `main`:

1. `release.yml` runs
2. `changesets/action` creates a "Version Packages" PR
3. That PR bumps `package.json` version and updates `CHANGELOG.md`
4. When the version PR is merged → `changeset publish --provenance`
5. Package is published to npm with SLSA provenance

## Manual Release

```bash
# Bump version
npx changeset version

# Review CHANGELOG.md and package.json

# Build and publish
npm run build
npm publish --provenance
```

## npm Provenance

The `--provenance` flag links the published package to its source:
- Verifiable build from this GitHub repo
- SLSA Build L2 attestation
- "Published from GitHub Actions" badge on npm
