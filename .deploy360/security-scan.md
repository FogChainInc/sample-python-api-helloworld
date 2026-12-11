<!-- Deploy360 Security Scan · https://github.com/FogChainInc/sample-python-api-helloworld @ main · 2026-12-11T22:31:15.605Z -->

Scan completed for `main`: **4 findings total — CRITICAL 0, HIGH 0, MEDIUM 2, LOW 2.**

### SAST
**Counts:** CRITICAL 0, HIGH 0, MEDIUM 2, LOW 2

Top findings:
1. `main.py:41` — `"python:S8415"` — Document this HTTPException with status code 404 in the `"responses"` parameter.
2. `main.py:57` — `"python:S8415"` — Document this HTTPException with status code 404 in the `"responses"` parameter.
3. `Dockerfile:9` — `"docker:S7031"` — Merge this RUN instruction with the consecutive ones.

### SCA
**Counts:** CRITICAL 0, HIGH 0, MEDIUM 0, LOW 0

No dependency/SBOM findings.

Build result: `SUCCESS`  
Report: build `14` for branch `main` on `https://github.com/FogChainInc/sample-python-api-helloworld`
