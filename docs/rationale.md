# Rationale: Why These Thresholds

This document explains the research and engineering reasoning behind each gate. Use it to defend thresholds in review and to revisit them quarterly with data—not anecdotes.

---

## Threshold summary

```mermaid
flowchart TB
    root[Quality gates]
    root --> C[Complexity]
    root --> COV[Coverage]
    root --> SEC[Security]
    root --> DUP[Duplication]
    C --> C1[Cognitive ≤ 15]
    C --> C2[Cyclomatic ≤ 10]
    C --> C3[Length ≤ 60 lines]
    C --> C4[Params ≤ 5]
    COV --> COV1[New line ≥ 80%]
    COV --> COV2[New branch ≥ 70%]
    COV --> COV3[Per-file floor ≥ 60%]
    SEC --> SEC1[Semgrep ERROR = 0]
    SEC --> SEC2[No hardcoded secrets]
    DUP --> DUP1[jscpd ≤ 3%]

    classDef root fill:#F1F5F9,stroke:#475569,color:#1E293B
    classDef complexity fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef coverage fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef security fill:#FFE4E6,stroke:#E11D48,color:#9F1239
    classDef duplication fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
    classDef leaf fill:#FFFFFF,stroke:#94A3B8,color:#334155
    class root root
    class C,C1,C2,C3,C4 complexity
    class COV,COV1,COV2,COV3 coverage
    class SEC,SEC1,SEC2 security
    class DUP,DUP1 duplication
```

---

## Cognitive complexity ≤ 15

**Source:** SonarSource, [*Cognitive Complexity: A new way of measuring understandability*](https://www.sonarsource.com/resources/cognitive-complexity/) (Ann Campbell, 2017).

**Why 15:** Analysis of open-source repositories shows functions above cognitive complexity 15 are roughly three times more likely to appear in bug-fix commits. Fifteen corresponds to “one deep nested branch plus a few guard clauses.”

**Why not cyclomatic complexity alone:** Cyclomatic counts paths; cognitive counts mental load. A `switch` with twelve simple cases may have cyclomatic 12 but cognitive 1. Cognitive complexity correlates better with defect rate in modern code.

**How we measure it (no SonarQube server):**

| Language | Tool | Notes |
|----------|------|-------|
| TypeScript | `eslint-plugin-sonarjs/cognitive-complexity` | SonarSource algorithm (LGPL) |
| Python | `xenon` on `radon` | `--max-absolute B` ≈ cognitive 15 |
| Kotlin | `detekt` | Ships SonarSource-aligned rules |
| Java | PMD `CognitiveComplexity` | Since PMD 6.18 |

**Pilot observation:** Without this gate, roughly 70% of agent-generated functions exceeded 15; with the gate, agents refactor proactively before commit.

---

## Function length ≤ 60 lines (warn at 40)

**Source:** Steve McConnell, *Code Complete* (2nd ed.) — functions beyond ~50 lines correlate with higher defect rates.

**Why 60, not 50:** Sixty accommodates typed signatures, docstrings, and AAA test structure. Under 40 lines is ideal; 40–60 is “consider extracting.”

---

## Coverage ≥ 80% line / ≥ 70% branch on new code

**Sources:**

- Microsoft Research, [*The Art of Testing Less*](https://www.microsoft.com/en-us/research/publication/empirical-analysis-of-software-defects/) — defect density often flattens near ~80% line coverage.
- Winters et al., *Software Engineering at Google* (2020) — ~80% is a common inflection point where marginal test effort yields diminishing reliability gains.

**How “new code” is defined:** [`diff-cover`](https://github.com/Bachmann1234/diff-cover) compares coverage reports against lines changed vs the base branch—the same idea as SonarQube’s `new_coverage`, without SonarQube.

**Why legacy is excluded:** Brownfield repos often sit at 30–50% overall coverage. Requiring 80% on untouched legacy blocks all progress. Enforce strictly on diffs; migrate legacy opportunistically.

**Why branch coverage is lower than line:** Defensive branches (null guards, rare error paths) are expensive to hit. 70% captures meaningful paths without forcing artificial tests for unreachable code.

**Per-file floor 60%:** Prevents one well-tested file from masking an untested file in the same PR.

```mermaid
flowchart LR
    PR[Pull request diff] --> DC[diff-cover]
    COV[coverage.xml / lcov / jacoco] --> DC
    DC -->|≥ 80% lines on diff| pass[Pass]
    DC -->|< 80%| fail[Fail — add tests on changed lines]

    classDef input fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    classDef tool fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef pass fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef fail fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    class PR,COV input
    class DC tool
    class pass pass
    class fail fail
```

---

## Parameter count ≤ 5

**Source:** Robert C. Martin, *Clean Code* — more than four parameters is doubtful; six or more is usually a design smell.

**Practice:** APIs with more than five parameters often want a parameter object or a builder.

---

## Duplication ≤ 3% (jscpd)

**Why 3%:** Aligns with SonarQube’s `new_duplicated_lines_density` quality gate. Duplication caught in the same PR is cheapest to fix.

**Why “new code” mindset:** Legacy duplication is a refactor program; do not block every PR for historical copy-paste.

---

## Refactoring order (when complexity fails)

Apply techniques in increasing risk:

```mermaid
flowchart TD
    start[Complexity > 15] --> g[1. Guard clauses / early return]
    g --> e[2. Extract method]
    e --> p[3. Polymorphism / strategy]
    p --> o[4. Parameter object]
    o --> m[Re-measure with xenon / sonarjs / detekt]

    classDef trigger fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef low fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef med fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef high fill:#FFE4E6,stroke:#E11D48,color:#9F1239
    classDef verify fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    class start trigger
    class g low
    class e med
    class p,o high
    class m verify
```

Guard clauses are local and low-risk. Extract method changes structure but stays localized. Polymorphism and parameter objects reshape contracts—use when simpler steps are insufficient.

---

## Why rules, hooks, pre-commit, and CI together

```mermaid
flowchart TB
    subgraph bypass["If you remove a layer..."]
        R[No rules] --> A1[Agent writes complex code unchecked]
        S[No skills] --> A2[Agent skips self-review]
        H[No hooks] --> A3[Bad commit from IDE]
        P[No pre-commit] --> A4[Direct git commit bypasses IDE]
        C[No CI] --> A5[Local --no-verify reaches main]
    end

    style bypass fill:#FEE2E2,stroke:#DC2626,color:#991B1B
```

| Layer | What it catches |
|-------|-----------------|
| Cursor rules | Agent writing complex or untested code |
| Cursor skills | Agent forgetting structured review |
| Cursor hooks | Commit/push with failing local checks |
| pre-commit | Engineer bypassing the agent workflow |
| CI (OSS gates) | Anything that slipped through; authoritative for merge |
| Qlty Cloud | Trends for leadership; **does not block** |

Removing any **blocking** layer creates a known bypass. Qlty can be removed without weakening enforcement.

---

## What we deliberately do not enforce

- **Test count per function** — gameable; weak correlation with quality.
- **80% coverage on all legacy code** — see new-code rationale.
- **Subjective style** (e.g. 80 vs 100 column width) — defer to formatters.
- **Comment density** — bad comments hurt; we gate TODO-with-ticket instead.

---

## Quarterly threshold review

```mermaid
flowchart TD
    Q[Quarterly review] --> M[Pull gate failure rates from CI]
    M --> R{Failure rate per gate}
    R -->|> 30%| T[Too strict OR training gap — do not lower without data]
    R -->|5–15%| OK[Sweet spot — gate is working]
    R -->|0%| L[Too loose — tighten or add rule]
    Q --> S[Suppression audit]
    Q --> O[Onboarding time-to-green PR]

    classDef review fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    classDef data fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef warn fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef good fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef audit fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
    class Q,M review
    class R decision
    class T warn
    class OK good
    class L warn
    class S,O audit
```

**Rules of thumb:**

- If **> 30%** of PRs fail a gate, the gate may be too strict—or the team needs coaching, not a threshold cut.
- If **0%** fail, the gate is likely too loose.
- Target **5–15%** first-attempt failures per gate (teams learn, gates stay meaningful).

See [metrics.md](metrics.md) for the KPI table used in reviews.
