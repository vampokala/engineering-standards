# GitHub Actions — Quality Workflow

The **canonical** reusable workflow is:

**[`.github/workflows/quality.yml`](../../.github/workflows/quality.yml)**

This directory keeps a reference copy for documentation and diffs. When you change the workflow, update **both** paths or consolidate to `.github/workflows/` only.

## Consumption from an application repo

```yaml
jobs:
  quality:
    uses: YOUR-ORG/engineering-standards/.github/workflows/quality.yml@main
    with:
      stack: "python,typescript"
      coverage_threshold: 80
    secrets: inherit
```

See [docs/architecture.md](../../docs/architecture.md) for the full pipeline diagram.
