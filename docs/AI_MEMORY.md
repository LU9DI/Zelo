# ai-memory: Evaluation and Privacy Guardrails

**Upstream project:** https://github.com/akitaonrails/ai-memory  
**Status in Zelo:** Reference/evaluation only. Not installed, not a runtime dependency, and not part of the end-user application.

## Why it is relevant

ai-memory is designed to provide long-term memory and handoffs across AI coding agents. Its current documentation describes a Rust service, project-scoped memory, Markdown knowledge pages as a source of truth, SQLite-backed retrieval, lifecycle observation capture, and Agent Skills that route agents to memory tools.

This can help maintain continuity across long Zelo research and engineering sessions. However, persistent memory introduces a new data store and capture surface. That is especially important in a project whose purpose is privacy protection.

## Non-negotiable safeguards before any installation

1. **Opt-in only.** Do not install the server, hooks, plugins, MCP integration, or automatic capture as part of routine repository setup.
2. **Developer data only.** ai-memory may contain project decisions and sanitized engineering notes. It must never be used to store Zelo end-user personal data or production user telemetry.
3. **No secrets.** Exclude API keys, access tokens, passwords, private keys, signing material, credentials, raw environment files, and sensitive vulnerability details.
4. **Minimize capture.** Prefer curated handoffs and explicit notes over unrestricted prompt, tool-output, or transcript capture.
5. **Local-first evaluation.** Determine where the server, database, Markdown pages, backups, logs, and optional models reside. Verify whether any configured provider or remote endpoint receives content.
6. **Scope isolation.** Confirm workspace/project scoping and ensure one repository or user cannot retrieve another project's memory.
7. **Retention and deletion.** Understand observation retention, page supersession, pruning, backups, and actual deletion semantics before enabling capture.
8. **Access control.** Review local network binding, authentication, MCP transport, filesystem permissions, and exposure beyond localhost.
9. **Auditability.** Review the exact version, release provenance, license, dependencies, configuration, hooks, and scripts before executing installation commands.
10. **No product coupling.** ai-memory is developer tooling only. Zelo must work without it and must not require its server, account, cloud, or proprietary model.

## Suggested evaluation sequence

1. Read the upstream README and current `docs/ARCHITECTURE.md`, `docs/usage.md`, `docs/design-decisions.md`, and capture/privacy documentation.
2. Record the exact upstream commit/release and license being evaluated.
3. Inspect installation scripts and the generated hook/skill payloads before running them.
4. Map every captured event, field, file path, destination, and retention path.
5. Test a local-only, minimal configuration using synthetic project notes only.
6. Verify project isolation, redaction, deletion, backup handling, and behavior when the service is unavailable.
7. Produce a decision record: `ADOPT`, `ADOPT_WITH_RESTRICTIONS`, or `REJECT/DEFER`.

## Current decision

**DEFER installation and automatic capture.** The potential workflow benefit is real, but Zelo has not yet completed a data-flow, retention, access-control, and threat-model review for this tooling. The project may still use the upstream documentation as a design reference and keep handoffs in reviewed repository documents.

## Upstream documentation

- Repository: https://github.com/akitaonrails/ai-memory
- Architecture: https://github.com/akitaonrails/ai-memory/blob/main/docs/ARCHITECTURE.md
- Usage and Agent Skills: https://github.com/akitaonrails/ai-memory/blob/main/docs/usage.md
- Design decisions: https://github.com/akitaonrails/ai-memory/blob/main/docs/design-decisions.md
