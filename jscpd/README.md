# jscpd — Copy/Paste Detection

[jscpd](https://github.com/kucherenko/jscpd) detects duplicated code across languages. It replaces SonarQube’s duplication metric in this toolkit.

**Default gate:** ≤ 3% duplicated lines (matches SonarQube `new_duplicated_lines_density`).

---

## Where it runs

```mermaid
flowchart TD
    local[Developer: npx jscpd] --> pc[pre-commit optional]
    pc --> ci[CI: quality workflow]
    ci -->|> 3%| fail[PR blocked]
    ci -->|≤ 3%| pass[Continue pipeline]

    classDef local fill:#CCFBF1,stroke:#0F766E,color:#134E4A
    classDef ci fill:#E0E7FF,stroke:#4338CA,color:#3730A3
    classDef fail fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef pass fill:#DCFCE7,stroke:#16A34A,color:#166534
    class local,pc local
    class ci ci
    class fail fail
    class pass pass
```

---

## Local

```bash
npx jscpd --config .jscpd.json .
```

Template config: [`.jscpd.json`](.jscpd.json). Bootstrap copies it to the application repo root.

---

## CI

From [`.github/workflows/quality.yml`](../.github/workflows/quality.yml):

```yaml
- name: Run jscpd
  run: |
    npx -y jscpd@4 \
      --threshold 3 \
      --reporters console,markdown \
      --output ./jscpd-report \
      --gitignore \
      --silent
```

---

## Supported languages

Python, TypeScript, JavaScript, Java, Kotlin, Go, Ruby, C/C++, PHP, and more — see [supported formats](https://github.com/kucherenko/jscpd/blob/master/supported_formats.md).

---

## Tuning

| Option | Purpose |
|--------|---------|
| `minTokens: 50` | Ignore trivial one-liners |
| `minLines: 5` | Ignore very short blocks |
| `ignore` | Exclude `generated/`, tests, vendor trees |

---

## jscpd vs PMD CPD

| Tool | Best for |
|------|----------|
| **jscpd** | Polyglot repos (default here) |
| **PMD CPD** | Java-only repos with Gradle `cpdCheck` |

For JVM-only shops, you may swap jscpd for CPD in your fork’s workflow.
