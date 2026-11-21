# Security & Governance Specification

Amazon-ML adheres to automated software assurance and supply-chain vulnerability tracking standards.

---

## 1. Security Scorecard

| Governance Pillar | Active Status | Implementation Mechanism |
| :--- | :--- | :--- |
| **CodeQL Static Analysis** | **Configured & Passing** | GitHub Actions `.github/workflows/codeql.yml` |
| **Automated Dependency Scans** | **Active** | Dependabot `.github/dependabot.yml` (`pip`, `docker`, `actions`) |
| **Secret Scanning** | **Enabled** | GitHub Repository Native Protection |
| **Push Protection** | **Active** | Pre-commit token & credential blocker |
| **Private Security Advisories** | **Enabled** | GitHub Security Advisory Gateway |
| **Continuous Integration** | **Active** | GitHub Actions `.github/workflows/ci.yml` |

---

## 2. CI/CD Pipelines

- **CodeQL Analysis (`codeql.yml`)**:
  - Triggers on push and pull requests to `main`, plus weekly automated cron scans.
  - Inspects Python AST for insecure deserialization, command injection, and data leak vectors.
- **Continuous Integration (`ci.yml`)**:
  - Validates Python syntax using `python -m compileall` across all modules.
  - Installs requirements in a clean virtual environment and verifies dependency resolution.
