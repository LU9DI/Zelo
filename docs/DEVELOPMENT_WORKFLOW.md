# Development Workflow: Spec Kit and Agent Skills

Zelo uses specification-driven development to keep research, design, implementation, and evidence separate. The project is currently in research and architecture definition; installing workflow tooling does not authorize product implementation.

## 1. Spec Kit

[GitHub Spec Kit](https://github.com/github/spec-kit) provides a spec-driven workflow for AI coding agents. Its current process uses agent skills such as `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-checklist`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-implement`, and `/speckit-converge`.

### Selected integration for Zelo: Cursor

The selected integration target is Cursor, using the exact Spec Kit key `cursor-agent`. Cursor's IDE integration installs skills under `.cursor/skills/speckit-<command>/SKILL.md`. The IDE setup does not require a separate CLI for Cursor itself. However, automated workflow dispatch has additional `cursor-agent` CLI requirements and documented flags that can bypass workspace trust prompts and approve MCP/tool actions. Do not enable or invoke automated dispatch without separately reviewing those permissions.

Official integration guide:  
https://github.github.com/spec-kit/integrations/cursor-agent.html

### Adoption in this existing repository

The repository already contains a project constitution at `.specify/memory/constitution.md`, authored before Spec Kit initialization. Preserve it as an owner-reviewable baseline.

Official existing-project guide:  
https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md

The documented Windows-friendly installation and initialization sequence is:

```powershell
uv tool install specify-cli
specify version
specify init --here --force --integration cursor-agent --script ps
```

Before running this sequence:

1. Use the dedicated adoption branch and confirm the working tree is clean.
2. Record the current commit and preserve the existing constitution.
3. Review the installed Specify CLI version and its release notes.
4. Run initialization only in the Zelo repository root.
5. Inspect the complete diff, especially `.specify/memory/constitution.md`, `.cursor/`, generated scripts, templates, and configuration.
6. Reject or revert unrelated changes, generated event hooks, or permission-expanding automation that has not been separately approved.

The current Spec Kit upgrade documentation states that initialization preserves an existing `.specify/memory/constitution.md` and creates it from a template only when missing. This is useful guidance, not a substitute for verifying the actual output from the exact CLI version used:
https://github.com/github/spec-kit/blob/main/docs/upgrade.md

Do not use a floating or unreviewed CLI version for a release-critical workflow. Record the exact version used in the adoption report. Do not run `--force` from `main` or against an unpreserved working tree.

### Recommended Zelo flow

For a production-bound feature:

1. `/speckit-constitution` — maintain project guardrails.
2. `/speckit-specify` — define one bounded feature or research deliverable.
3. `/speckit-clarify` — resolve material ambiguity.
4. `/speckit-plan` — design the approach and architecture.
5. `/speckit-checklist` — validate domain-specific requirements.
6. `/speckit-tasks` — create reviewable tasks.
7. `/speckit-analyze` — check consistency and constitution compliance.
8. Owner approval gate — explicitly authorize implementation.
9. `/speckit-implement` — implement only the approved scope.
10. `/speckit-converge` — validate completion and remaining gaps.

For research-only tasks, stop after producing the research specification, plan, and evidence report. Do not invoke implementation merely to complete a workflow sequence.

## 2. Project Agent Skills

Project-authored skills live in `.agents/skills/` and follow the Agent Skills format: each skill is a directory containing a `SKILL.md` with YAML frontmatter (`name` and `description`) followed by instructions.

Current Zelo skills:

- `zelo-privacy-research` — research questions, hypotheses, methods, evidence, and limitations.
- `zelo-platform-feasibility` — Android/iOS capability analysis without assuming privileged access.
- `zelo-evidence-audit` — baseline, acceptance criteria, reproducibility, and verdict discipline.
- `zelo-ai-memory` — safe, optional use of persistent developer-agent memory.

These are guidance files for compatible agents; they do not install an agent, run commands, or grant access to tools by themselves.

## 3. ai-memory (akitaonrails) — optional developer tooling

Reference project: https://github.com/akitaonrails/ai-memory

ai-memory is a separate long-term memory and cross-agent handoff system. Its documented design includes lifecycle capture, project-scoped memory, Markdown knowledge pages, SQLite-backed retrieval, and Agent Skills routing. It is not a Zelo dependency and must never become part of the end-user privacy product without a separate architecture and privacy decision.

Read `docs/AI_MEMORY.md` before installing or enabling it.

## 4. Change-control gates

For every substantive task:

- Record the starting commit and working-tree state.
- Work on an isolated branch/worktree.
- State whether the task is research-only, documentation-only, or implementation.
- Define acceptance criteria before implementation and tests.
- Keep changes scoped and reviewable.
- Report commands, results, test failures, and untested areas.
- Do not deploy, release, or merge without explicit authorization.

## Upstream references

- Spec Kit: https://github.com/github/spec-kit
- Spec Kit quickstart: https://github.com/github/spec-kit/blob/main/docs/quickstart.md
- Spec Kit adoption for existing repositories: https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md
- Cursor integration: https://github.github.com/spec-kit/integrations/cursor-agent.html
- Spec Kit upgrade and constitution preservation: https://github.com/github/spec-kit/blob/main/docs/upgrade.md
- Agent Skills format: https://github.com/microsoft/skills
- ai-memory: https://github.com/akitaonrails/ai-memory
