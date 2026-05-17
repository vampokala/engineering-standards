# Metrics: What We Measure

A dashboard only helps if the team reviews it regularly. This page defines KPIs, data sources, and what to do when a metric moves the wrong way.

---

## Metrics flow

```mermaid
flowchart LR
    subgraph sources["Data sources"]
        GHA[GitHub Actions]
        Q[Qlty Cloud optional]
        C[Cursor hook logs optional]
    end

    subgraph review["Review cadence"]
        W[Weekly leadership]
        Qr[Quarterly threshold]
    end

    GHA --> W
    Q --> W
    C --> W
    W --> Qr
    Qr --> R[rationale.md updates]

    style sources fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    style review fill:#DCFCE7,stroke:#16A34A,color:#166534
    style R fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
```

---

## Top-line KPIs (weekly)

| Metric | Source | Target | If missed |
|--------|--------|--------|-----------|
| % PRs passing `quality` on first attempt | GitHub Actions | ≥ 70% | Identify failing step; usually diff-cover |
| Cognitive complexity p95 (new code) | xenon CI logs / Qlty | ≤ 12 | Groom refactor backlog |
| New-code line coverage (monthly) | diff-cover + Qlty | ≥ 80% | Coach test writing in review |
| Semgrep ERROR findings / week | GitHub Actions | 0 | Stop-the-line; fix same day |
| Duplicate lines % | jscpd / Qlty trend | < 3% | Schedule dedup refactor |
| AI lint issues caught by hooks | Cursor logs | Trend down | Tune rules/skills |
| Agent finish → PR merge time | GitHub | Track trend | High = friction; inspect gates |

**Example trend (replace with your data):**

| Week | First-attempt pass % | Target |
|------|----------------------|--------|
| W1 | 62% | ≥ 70% |
| W2 | 68% | ≥ 70% |
| W3 | 74% | ≥ 70% |
| W4 | 78% | ≥ 70% |

Export from GitHub Actions analytics, Qlty PR analytics, or your BI tool.

---

## Qlty Cloud widgets (optional)

When [Qlty](../qlty/README.md) is enabled (`.qlty/qlty.toml` + GitHub App):

1. **Smells trend** — complexity, duplication, churn
2. **Coverage trend** — trailing 90 days
3. **Maintainability rating** — per-file A–F
4. **Hotspots** — high churn + low coverage
5. **PR analytics** — first-attempt pass rate, cycle time

Without Qlty, use CI artifacts: `diff-coverage.html`, `jscpd-report/`, complexity logs from xenon/radon.

---

## GitHub Actions artifacts

Every `quality` run can publish:

| Artifact | Use |
|----------|-----|
| `diff-coverage.html` | Per-PR diff coverage drill-down |
| `diff-coverage.md` | Sticky PR comment (workflow built-in) |
| `jscpd-report/` | Duplication markdown report |

Aggregate trends with [github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark) or your observability stack.

---

## Engineer self-serve (local)

The `pre-pr-checklist` skill prints a markdown scorecard—paste into the PR description for reviewer context:

```bash
bash .cursor/skills/pre-pr-checklist/scripts/check-pr.sh
```

---

## When metrics mislead

| Signal | False comfort | What to verify |
|--------|---------------|----------------|
| Coverage spike | New files with no assertions | Assertion density, mutation testing sample |
| Complexity drop | Refactor changed behavior | Integration tests, not only unit count |
| 0% gate failures | Gate too loose | Temporarily tighten or add rule in pilot |
| Many suppressions “paid back” | Silent local bypass | Run suppression audit script |

---

## Quarterly review checklist

```mermaid
flowchart TD
    Q[Quarterly review meeting] --> T[Thresholds still valid? — rationale.md]
    Q --> F[Gate failure rates 5–15%?]
    Q --> S[Suppression audit — expired / extended?]
    Q --> O[New engineer time-to-first green PR?]
    Q --> L[Linters/tools to add or retire?]
    T --> A[Action items into backlog]
    F --> A
    S --> A
    O --> A
    L --> A

    classDef hub fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    classDef check fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef audit fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#166534
    class Q hub
    class T,F,O,L check
    class S audit
    class A outcome
```

- [ ] Thresholds documented in [rationale.md](rationale.md) still match team reality
- [ ] Each gate’s first-attempt failure rate is in the 5–15% band
- [ ] No gate stuck at 0% or > 30% without a plan
- [ ] Suppression audit complete ([exception-process.md](exception-process.md))
- [ ] Onboarding feedback captured ([onboarding.md](onboarding.md))
- [ ] Tooling changelog (added/removed rules)

---

## Related

- [architecture.md](architecture.md) — where metrics originate in CI
- [rationale.md](rationale.md) — threshold definitions
