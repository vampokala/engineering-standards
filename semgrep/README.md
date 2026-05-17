# Semgrep — Security and Correctness

[Semgrep](https://semgrep.dev/) is an OSS static analyzer for security (OWASP Top 10, CWE, secrets) and language-specific bug patterns. It replaces SonarQube’s security category in this toolkit.

---

## Pipeline position

```mermaid
flowchart TD
    S[semgrep ci] --> sev{Severity}
    sev -->|ERROR| block[Blocks merge]
    sev -->|WARNING| report[Reported, non-blocking]
    sev -->|INFO| observe[Observation only]
    block --> sarif[Optional SARIF → GitHub Security tab]

    classDef scan fill:#FFE4E6,stroke:#E11D48,color:#9F1239
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef block fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef warn fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef info fill:#EDE9FE,stroke:#7C3AED,color:#5B21B6
    classDef export fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    class S scan
    class sev decision
    class block block
    class report warn
    class observe info
    class sarif export
```

---

## Local

```bash
pip install semgrep
semgrep ci --config=p/security-audit --config=p/owasp-top-ten
```

Custom rules: copy [`.semgrep.yml`](.semgrep.yml) to your app repo (bootstrap does this when missing).

---

## CI

From [`.github/workflows/quality.yml`](../.github/workflows/quality.yml):

```yaml
- name: Semgrep
  uses: returntocorp/semgrep-action@v1
  with:
    config: >-
      p/security-audit
      p/owasp-top-ten
      p/cwe-top-25
      p/secrets
      p/python
```

ERROR-level findings fail the job. WARNING is visible but non-blocking; INFO is observation.

---

## Custom rules example

Add to `.semgrep.yml` in your application repo:

```yaml
rules:
  - id: no-print-statements
    pattern: print(...)
    message: Use structured logging, not print()
    severity: WARNING
    languages: [python]

  - id: no-hardcoded-jwt-secret
    patterns:
      - pattern: $X = "..."
      - metavariable-regex:
          metavariable: $X
          regex: (?i).*(secret|password|api_key).*
    message: Hardcoded secret — use environment variables
    severity: ERROR
    languages: [python, javascript, typescript]
```

---

## Semgrep Cloud (optional)

[Semgrep Cloud](https://semgrep.dev/products/cloud/) adds dashboards and PR integration. Set `SEMGREP_APP_TOKEN` in GitHub secrets. The **CLI alone is sufficient** for blocking gates.

---

## Related

- [docs/exception-process.md](../docs/exception-process.md) — when a finding cannot be fixed immediately
- [docs/architecture.md](../docs/architecture.md) — full CI diagram
