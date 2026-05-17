# reviewdog — Inline PR Comments

[reviewdog](https://github.com/reviewdog/reviewdog) turns linter output into **GitHub pull request review comments** on the changed lines. It is free, open source, and replaces SonarQube’s “comment on the PR diff” experience.

---

## Role in the pipeline

```mermaid
flowchart LR
    L[Ruff / ESLint / etc.] --> RD[reviewdog]
    RD --> PR[Inline comments on diff]
    G[diff-cover / Semgrep / jscpd] --> BLOCK[Blocks merge separately]

    classDef lint fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef info fill:#E0F2FE,stroke:#0284C7,color:#075985
    classDef block fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    class L,RD lint
    class PR info
    class G,BLOCK block
```

reviewdog is **informational layout** for humans; hard gates (coverage, security, duplication) run as separate CI steps. See [docs/architecture.md](../docs/architecture.md).

---

## CI usage

Wired in [`.github/workflows/quality.yml`](../.github/workflows/quality.yml):

```yaml
- name: Python lint (ruff) with reviewdog
  uses: reviewdog/action-ruff@v1
  with:
    reporter: github-pr-review
    fail_on_error: true
    level: error
  env:
    REVIEWDOG_GITHUB_API_TOKEN: ${{ secrets.GITHUB_TOKEN }}

- name: TS lint (eslint-plugin-sonarjs) via reviewdog
  uses: reviewdog/action-eslint@v1
  with:
    reporter: github-pr-review
    eslint_flags: "src/**/*.{ts,tsx}"
    fail_on_error: true
```

---

## Reporter modes

| Reporter | Behavior |
|----------|----------|
| `github-pr-review` | Review comments on the PR diff (**recommended**) |
| `github-pr-check` | Annotations on the Files tab |
| `github-check` | Status check only (no PR comment) |

---

## Supported tools

Most linters work via built-in actions or custom `efm` / `rdjson` formats. See the [reviewdog input format list](https://github.com/reviewdog/reviewdog#input-format).

---

## reviewdog vs Qlty

| Tool | Strength |
|------|----------|
| **reviewdog** | Per-line findings from raw linter output; no SaaS required |
| **Qlty** | Cross-tool PR summary and historical dashboard |

Use both for granular diff comments plus trend visibility.
