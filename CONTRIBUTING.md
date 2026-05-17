# Contributing

Thank you for helping improve Engineering Standards for the wider community.

## What we welcome

- New or updated **Cursor rules** and **skills** with clear, actionable steps
- **pre-commit** hook bundles for additional languages
- **CI workflow** improvements that stay OSS-first (blocking gates must not depend on paid SaaS)
- **Documentation** fixes, diagrams, and onboarding clarity
- **Threshold changes** only with updated rationale in `docs/rationale.md` and evidence from pilot data

## What we avoid

- Lowering default thresholds without documented justification
- Adding merge-blocking steps that require proprietary-only services
- Org-specific secrets, URLs, or internal wiki links in shared docs (use placeholders like `YOUR-ORG`)

## Development workflow

1. Fork the repository and create a branch from `main`.
2. Make focused changes; keep PRs reviewable (one concern per PR when possible).
3. Test bootstrap on a sample app repo:
   ```bash
   ./scripts/bootstrap.sh --stack=python --target=/path/to/sample-repo
   ```
4. Open a pull request describing **what** changed and **why**, including any threshold impact.

## Code of conduct

Be respectful and constructive in reviews. The goal is reliable software for end users, not winning debates about linter preferences.
