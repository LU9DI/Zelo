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

## Upstream behaviors that affect the privacy assessment

The following are documented upstream behaviors observed during the Zelo review on 2026-12-04. They are not claims that the local configuration has been tested.

- **Capture exclusions are limited.** The upstream `[capture] ignore_paths` setting excludes recognized file-tool events under configured paths before spooling or sending. The upstream documentation explicitly says this is not a general prompt/output DLP filter. It must not be treated as a guarantee that secrets or sensitive text cannot enter memory.
- **Some retention defaults are non-expiring.** The documented defaults set `observation_retention_days = 0`, `token_call_tool_retention_days = 0`, and `ledger_retention_months = 0`; zero means those respective records are not pruned by those retention settings. The documented page decay policy separately includes a 180-day hard-delete threshold. Actual deletion, version history, backups, and all data classes must be evaluated independently.
- **Local MCP is not the same as automatic capture.** Upstream documentation distinguishes MCP-only clients from clients with lifecycle hooks. MCP-only can provide memory queries and manually requested handoffs without automatic session capture. Prefer this narrower mode for any initial experiment.
- **Network and authentication are configuration-sensitive.** The upstream MCP guide documents a loopback default at `127.0.0.1:49374`, file-backed bearer-token handling for fresh installations, and bearer authentication for remote server configurations. Do not expose a remote endpoint or LAN listener during the initial evaluation.

Sources: upstream `docs/ARCHITECTURE.md`, `docs/usage.md`, and `docs/mcp-install.md`. Re-check these documents against the exact upstream commit selected for any future evaluation; upstream `main` can change.

## Suggested evaluation sequence

1. Read the upstream README and current `docs/ARCHITECTURE.md`, `docs/usage.md`, `docs/design-decisions.md`, `docs/mcp-install.md`, and capture/privacy documentation.
2. Record the exact upstream commit/release and license being evaluated.
3. Inspect installation scripts and the generated hook/skill payloads before running them.
4. Map every captured event, field, file path, destination, and retention path.
5. If approved for a local experiment, start with MCP-only, loopback-only, no hooks, no automatic capture, and synthetic project notes.
6. Verify project isolation, redaction limits, deletion, backup handling, network binding, authentication, and behavior when the service is unavailable.
7. Only after a separate approval, evaluate lifecycle hooks and automatic capture as a distinct higher-risk phase.
8. Produce a decision record: `ADOPT`, `ADOPT_WITH_RESTRICTIONS`, or `REJECT/DEFER`.

## Current decision

**DEFER installation and automatic capture.** The potential workflow benefit is real, but Zelo has not yet completed a data-flow, retention, access-control, and threat-model review for this tooling. The project may still use the upstream documentation as a design reference and keep handoffs in reviewed repository documents.

## Upstream documentation

- Repository: https://github.com/akitaonrails/ai-memory
- Architecture: https://github.com/akitaonrails/ai-memory/blob/main/docs/ARCHITECTURE.md
- Usage and Agent Skills: https://github.com/akitaonrails/ai-memory/blob/main/docs/usage.md
- MCP installation and client behavior: https://github.com/akitaonrails/ai-memory/blob/main/docs/mcp-install.md
- Design decisions: https://github.com/akitaonrails/ai-memory/blob/main/docs/design-decisions.md
