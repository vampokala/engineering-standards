# Exception Process

Quality gates protect production. Exceptions exist when reality is more complex than a single numeric threshold—but they must be **visible, time-boxed, and reviewed**.

---

## Decision flow

```mermaid
flowchart TD
    start[Gate blocks your change] --> valid{Valid exception reason?}
    valid -->|no| fix[Fix: test, refactor, or redesign]
    valid -->|yes| type{Exception type?}

    type -->|generated / vendor / long-lived path| perm[Type 1: Path exclusion PR]
    type -->|single-site, time-bound| temp[Type 2: Inline suppression with ticket + expiry]

    perm --> review1[Review by quality owners]
    temp --> review2[Review in PR + monthly audit]

    fix --> merge[Merge when gates pass]
    review1 --> merge
    review2 --> merge

    classDef block fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef fix fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef perm fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef temp fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
    classDef review fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    classDef merge fill:#CCFBF1,stroke:#0F766E,color:#134E4A
    class start block
    class valid,type decision
    class fix fix
    class perm perm
    class temp temp
    class review1,review2 review
    class merge merge
```

---

## When to request an exception

### Valid reasons

| Reason | Typical approach |
|--------|------------------|
| **Generated code** (OpenAPI, protobuf, parsers) | Path exclusion from coverage/complexity |
| **Vendor SDK** | Path exclusion or documented integration test gap |
| **P0 hotfix** | Time-boxed suppression (24–72h), pay back immediately after |
| **Migration code** | Path exclusion + documented removal date |

### Invalid reasons

- “It’s too hard to test.”
- “The agent couldn’t figure it out.”
- “We don’t have time.”
- “This is a small change.”

---

## Type 1: Permanent path exclusions

For generated trees, vendor wrappers, or migration folders that should never gate the same way as hand-written code.

### Coverage exclusions

**Python** (`pyproject.toml` or `.coveragerc`):

```toml
[tool.coverage.run]
omit = [
    "src/generated/*",
    "src/migrations/*",
]
```

**TypeScript** (Vitest/Jest `coveragePathIgnorePatterns` in config):

```json
"coveragePathIgnorePatterns": ["/src/generated/", "/src/vendor_sdk/"]
```

**JVM** (Gradle JaCoCo):

```kotlin
tasks.jacocoTestReport {
    classDirectories.setFrom(
        files(classDirectories.files.map {
            fileTree(it) { exclude("**/generated/**") }
        })
    )
}
```

### Duplication / lint exclusions

- **jscpd:** add paths to `ignore` in `.jscpd.json`
- **ESLint / Ruff:** use scoped `ignore` patterns for generated directories only

Submit changes via PR with approval from your **quality owners** (e.g. `@eng-quality` team). Document *why* the path is excluded in the PR description.

---

## Type 2: Time-boxed inline suppressions

For a single unavoidable violation at one site.

### Format examples

**Python:**

```python
# noqa: B008  # PROJ-1234: vendor SDK requires mutable default; remove by 2026-06-01
```

**TypeScript:**

```typescript
// eslint-disable-next-line sonarjs/cognitive-complexity -- PROJ-1234: state machine; refactor in PROJ-1235; expires 2026-06-01
```

**Java:**

```java
@SuppressWarnings("PMD.CognitiveComplexity") // PROJ-1234: state machine; expires 2026-06-01
```

### Rules

1. **Must reference a ticket** (Jira, Linear, GitHub issue)—bare suppressions should fail review.
2. **Must include an expiry date** — maximum 30 days from approval unless extended via new ticket.
3. **Expired suppressions should fail CI** — run `scripts/audit-suppressions.sh` in CI when you add it to your org fork.
4. **Monthly review** — quality owners audit active suppressions.

---

## Hotfix fast path

```mermaid
sequenceDiagram
    box rgba(254, 243, 199, 1) Incident
        participant Eng as Engineer
        participant Lead as On-call lead
    end
    box rgba(254, 226, 226, 1) Enforcement
        participant CI as CI / branch protection
    end

    Eng->>Lead: P0 incident needs gate bypass
    Lead->>Lead: Approve 24–72h exemption ticket
    Eng->>CI: Merge with documented suppression
    Note over Eng,CI: Pay back: remove suppression within SLA
    Eng->>Lead: Post-incident: tests + remove exemption
```

Hotfix exemptions require same-day approval from an on-call or engineering lead and a follow-up task to remove the suppression.

---

## Review SLA (suggested)

| Request type | Target response |
|--------------|-----------------|
| Permanent path exclusion | 2 business days |
| Hotfix exemption | Same day |
| Suppression extension | Requires new ticket; treated as debt |

---

## Tracking

Maintain visibility in:

| Location | Holds |
|----------|--------|
| Coverage/lint ignore config | Permanent path exclusions |
| Inline comments with ticket + date | Time-boxed suppressions |
| Issue tracker component (e.g. `eng-debt`) | All active exceptions |

**Quarterly audit** should publish:

- Active suppressions
- Suppressions removed (paid back)
- Extensions granted (flag owners—extensions are a smell)

---

## Anti-patterns we reject

- `# noqa` without rule code or ticket reference
- `eslint-disable-next-line` without explanation
- Broadening `coverage.omit` to make a PR pass instead of writing tests
- Lowering defaults in `.quality.yml` without org-level review (same bar as permanent exclusions)

When in doubt: **write the test**, **refactor the function**, or **open an exception ticket**. Do not silently bypass.

---

## Related

- [rationale.md](rationale.md) — default thresholds
- [metrics.md](metrics.md) — suppression counts in quarterly review
