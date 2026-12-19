# Rules for coding agents

This project keeps a fixed architecture, described in `openspec/specs/`. It is improved step by step, never rebuilt.

- Before changing anything, read `openspec/specs/` and `openspec/config.yaml`.
- Every change that alters behaviour goes through OpenSpec: `/openspec-propose` → review by the owner → `/openspec-apply-change` → `/openspec-archive-change`.
- Do not rewrite, restructure, rename or replace working parts. Extend them.
- If the code and `openspec/specs/` disagree, report it and ask; do not "fix" either side on your own.
