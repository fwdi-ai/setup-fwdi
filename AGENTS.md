# AGENTS.md

Canonical, vendor-neutral operating guide for coding agents working in **`fwdi-ai/setup-fwdi`** (official GitHub Action for installing the native Rust Forward Intelligence CLI `fwdi` with SHA-256 verification and optional keyless OIDC authentication).

## Branch Promotion & Git Workflow

- Feature and fix PRs target **`test`** (`--base test`).
- Production releases promote **`test`** → **`main`**.
- Use `agent/*` branch naming and Conventional Commits.

## Verification

- Validate action metadata (`action.yml`) and workflow checks (`.github/workflows/ci.yml`) before opening a PR.
- Keep `AGENTS.md` vendor-neutral per `fwdi-ai/workspace/docs/standards/AGENT_WORKSPACE_STANDARD.md` (no `.cursor/`, `.claude/`, `.codex/`, or `CLAUDE.md`).
