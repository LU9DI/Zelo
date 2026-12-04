---
name: zelo-ai-memory
description: Evaluate or use optional persistent memory and cross-agent handoff tools for Zelo development without exposing secrets or personal data.
---

# Zelo ai-memory Safety

Read `docs/AI_MEMORY.md` before any setup or use.

## Default behavior

- Treat ai-memory as optional developer infrastructure, never a Zelo runtime dependency.
- Do not install or enable hooks, automatic capture, MCP servers, plugins, or remote providers unless the project owner explicitly requests it.
- Prefer reviewed, curated project notes and handoffs over broad transcript capture.
- Store only sanitized project context, decisions, and reproducible engineering notes.

## Never store

- End-user personal or sensitive data.
- Passwords, API tokens, credentials, private keys, signing material, or raw environment files.
- Unredacted security reports, exploit details, private correspondence, or proprietary data.
- Production logs or real user transcripts.

## Before enabling

Review the exact upstream version and license; inspect scripts and generated skills; map data flows, scope isolation, network binding, authentication, retention, deletion, backups, and provider destinations. Use synthetic data for tests. Document the decision and residual risks.

If any of these properties cannot be verified, recommend deferral rather than assuming the configuration is safe.
