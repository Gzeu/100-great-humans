# CI audit — 100-great-humans

Last detected failure: test (3.10, 20): ImportError while importing test module '/home/runner/work/100-great-humans/100-great-humans/api/test_api.py'.

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (Python)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
