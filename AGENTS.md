# AGENTS.md — twaynedev profile

- **Owns:** the public GitHub profile page (`README.md`) and its images (`assets/`).
- **Checks:** `pre-commit run --all-files`. `scripts/public_gate.py` (tests: `tests/test_public_gate.py`, also run in CI) fails when a tracked file names a lab host or a storage path; gitleaks scans every pull request.
