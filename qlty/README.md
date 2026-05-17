# Qlty Cloud — Observation Dashboard

[Qlty Cloud](https://qlty.sh) provides SonarQube-like **trends and PR summaries**: complexity, churn, duplication, maintainability ratings. Free for up to five users.

**This integration is observation-only.** Merge blocking stays in OSS tools (`diff-cover`, Semgrep, jscpd, `xenon`, `eslint-plugin-sonarjs`, `detekt`, `PMD`). If Qlty is down, your gates still run.

---

## Enforcement vs observation

```mermaid
flowchart TB
    subgraph blocking["Blocks merge"]
        DC[diff-cover]
        SG[Semgrep ERROR]
        JC[jscpd]
        XC[Complexity tools]
    end

    subgraph optional["Does not block"]
        Q[Qlty upload + dashboard]
    end

    CI[GitHub Actions quality job] --> blocking
    CI -.-> optional

    style blocking fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    style optional fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
    classDef ci fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    class CI ci
```

---

## Setup

### 1. Sign up

1. Go to [https://qlty.sh](https://qlty.sh)
2. Sign in with GitHub
3. Install the Qlty GitHub App on your organization

### 2. Add project config

```bash
cp /path/to/engineering-standards/qlty/qlty.toml .qlty/qlty.toml
git add .qlty/qlty.toml
git commit -m "chore: add Qlty config"
```

Bootstrap copies this file when `.qlty/qlty.toml` does not already exist.

### 3. CI integration

In [`.github/workflows/quality.yml`](../.github/workflows/quality.yml):

```yaml
- name: Upload coverage to Qlty Cloud
  if: inputs.enable_qlty
  uses: qltysh/qlty-action/coverage@v1
  continue-on-error: true
  with:
    oidc: true
    token: ${{ secrets.QLTY_COVERAGE_TOKEN }}
    files: |
      coverage.xml
      coverage/lcov.info
```

Prefer **OIDC**; alternatively set `QLTY_COVERAGE_TOKEN` in repository secrets.

### 4. Verify on a PR

- Qlty bot may comment with findings and coverage delta
- Dashboard shows smell trends and hotspots
- No required check should turn red **only** because of Qlty

---

## What Qlty does not replace

- Local **pre-commit** and **Cursor hooks** — still your first line of defense
- **diff-cover** and other OSS gates — still authoritative for merge

Disable Qlty per workflow with `enable_qlty: false` if you want CI artifacts only.

---

## Related

- [docs/metrics.md](../docs/metrics.md) — KPIs from Qlty widgets
- [reviewdog/README.md](../reviewdog/README.md) — per-line PR comments
