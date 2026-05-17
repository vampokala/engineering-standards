# Documentation

Engineering Standards documentation for adopters and contributors.

## Diagram color legend (light mode)

Mermaid diagrams use a consistent palette so layers are easy to tell apart on GitHub:

| Color | Meaning | Example |
|-------|---------|---------|
| Blue | Steer / guidance (rules, skills, tools) | Cursor rules, diff-cover |
| Teal | Local gates (hooks, pre-commit) | `gate-git-commit` |
| Amber | Decisions, Git steps, warnings | “Which gate failed?” |
| Red | Blocking / merge gates / failures | CI quality check, Semgrep ERROR |
| Green | Pass / fix / success paths | Job succeeds, valid fix |
| Purple | Observation-only (non-blocking) | Qlty dashboard |
| Indigo | Platform / CI orchestration | GitHub Actions |
| Rose | Security-specific | Semgrep, secret rotation |

Sequence diagrams use colored `box` regions for the same groupings.

| Document | Audience | Contents |
|----------|----------|----------|
| [onboarding.md](onboarding.md) | Developers | 15-minute setup, daily workflow, troubleshooting |
| [architecture.md](architecture.md) | Leads, platform | Layer model, PR/CI diagrams, bootstrap flow |
| [rationale.md](rationale.md) | Reviewers, leads | Threshold research, quarterly review process |
| [exception-process.md](exception-process.md) | All engineers | Exemptions, suppressions, anti-patterns |
| [metrics.md](metrics.md) | Engineering managers | KPIs, dashboards, quarterly checklist |

## Tool-specific guides

| Path | Topic |
|------|--------|
| [../qlty/README.md](../qlty/README.md) | Optional Qlty Cloud dashboard |
| [../semgrep/README.md](../semgrep/README.md) | Security scanning |
| [../jscpd/README.md](../jscpd/README.md) | Duplication detection |
| [../reviewdog/README.md](../reviewdog/README.md) | Inline PR comments |
| [../ci/github-actions/README.md](../ci/github-actions/README.md) | Reusable CI workflow |

Start with the [main README](../README.md) for repository overview and quick start.
