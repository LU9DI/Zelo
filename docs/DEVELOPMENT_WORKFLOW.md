# Development Workflow: Spec Kit and Agent Skills

Zelo uses specification-driven development to keep research, design, implementation, and evidence separate. The project is currently in research and architecture definition; installing workflow tooling does not authorize product implementation.

## 1. Spec Kit

[GitHub Spec Kit](https://github.com/github/spec-kit) provides a spec-driven workflow for AI coding agents. Its current process uses agent skills such as `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-checklist`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-implement`, and `/speckit-converge`.

### Adoption in this existing repository

Do not initialize over the repository blindly. First create a reviewable baseline and inspect the target paths.

Official existing-project guide:  
https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md

The documented adoption command is:

```bash
uv tool install specify-cli
specify init --here --force --integration <integration-key>
```

Replace `<integration-key>` with the key for the coding agent actually in use. The `--force` flag permits initialization in a non-empty directory and can replace conflicting managed files. Run it only after committing or otherwise preserving a baseline, then inspect the complete diff. Do not run it as an unreviewed setup step.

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
- Agent Skills format: https://github.com/microsoft/skills
- ai-memory: https://github.com/akitaonrails/ai-memory
