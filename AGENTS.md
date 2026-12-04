# Zelo — Agent Instructions

These instructions apply to AI coding agents working in this repository.

## Project state

Zelo is in **research and architecture definition**. Do not imply that a feature exists merely because it appears in the roadmap, a specification, or a design proposal.

## Mandatory working rules

1. Read `README.md`, the relevant specifications, and the current project decisions before proposing changes.
2. Distinguish facts, measured evidence, assumptions, hypotheses, and unresolved questions.
3. Respect the platform security models of Android and iOS. Never assume root, jailbreak, private APIs, arbitrary cross-app memory access, TLS interception, or access to another app's encrypted payload.
4. Prefer data minimization and least privilege. Do not weaken TLS, end-to-end encryption, authentication, or platform security controls.
5. Treat compatibility and user safety as first-class requirements. Fail conservatively when a transformation could break an essential workflow.
6. Keep enforcement deterministic, explainable, and testable. AI may assist analysis but must not silently make opaque security decisions.
7. No mandatory account, cloud service, proprietary provider, telemetry, or collection of user data may be introduced without an explicit product decision and privacy review.
8. Do not add dependencies, choose a license, claim production readiness, or change supported platforms without documenting the decision.
9. Do not implement a research proposal until the owner has approved the relevant specification and implementation gate.
10. Never deploy, publish a release, rewrite Git history, or push directly to `main` unless explicitly authorized.

## Required workflow for substantive changes

Use Spec Kit (see `docs/DEVELOPMENT_WORKFLOW.md`) for bounded feature work:

`constitution → specify → clarify → plan → checklist → tasks → analyze → implement → converge`

For research-only work, do not force implementation steps. Produce a research brief with methods, evidence, limitations, and a clear decision recommendation.

## Evidence and audit discipline

- Record the baseline commit and working-tree state before substantial work.
- Use an isolated branch or worktree.
- Define acceptance criteria before testing.
- Preserve test output and reproducible commands.
- Report exact scope, omissions, failures, and limitations.
- Do not call a result PASS if required evidence is missing; use PARTIAL, BLOCKED, or NOT RUN as appropriate.

## Privacy when using developer-agent memory

Read `docs/AI_MEMORY.md` before enabling any persistent memory, lifecycle hooks, transcript capture, or external memory server. Memory tooling is optional developer infrastructure, not part of the Zelo product. Never store end-user personal data, secrets, credentials, private keys, or unredacted security reports in agent memory.
