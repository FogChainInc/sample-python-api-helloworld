<!-- Deploy360 Compliance Check · https://github.com/FogChainInc/sample-python-api-helloworld @ main · 2026-12-07T20:43:13.377Z -->

# Deploy360 Compliance Check

- Repository: https://github.com/FogChainInc/sample-python-api-helloworld
- Branch: main
- Scan: #127 (scan_codebase) at 2026-12-07T20:42:58
- Findings: 2 (2 shown inline in the Problems panel)

## SSDF (NIST SP 800-218) evidence

- PW.7.2 Code review / analysis performed on this repository
- PW.5.1 Secure-coding adherence checked via SAST (2 findings)
- PW.4.4 Third-party component verification via SCA (0 findings)
- RV.1.2 Code reviewed to identify latent vulnerabilities

Remediating the findings below is further evidence toward RV.2.2
(plan and implement risk responses).

## Findings (2)

### MEDIUM (2)

- `main.py:41` **python:S8415** — Document this HTTPException with status code 404 in the "responses" parameter. (SSDF PW.5.1)
- `main.py:57` **python:S8415** — Document this HTTPException with status code 404 in the "responses" parameter. (SSDF PW.5.1)

---

Fix flow: open a flagged file, then ask Continue `/deploy360-fix` to get a
remediation grounded in this report. Re-run the Compliance Check after
fixing to refresh the diagnostics and this evidence file.
