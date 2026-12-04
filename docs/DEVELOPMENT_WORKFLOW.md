# Development Workflow: Spec Kit and Agent Skills

Zelo uses specification-driven development to keep research, design, implementation, and evidence separate. The project is currently in research and architecture definition; installing workflow tooling does not authorize product implementation.

## 1. Spec Kit

[GitHub Spec Kit](https://github.com/github/spec-kit) provides a spec-driven workflow for AI coding agents. Its current process uses skills or commands such as /speckit-constitution, /speckit-specify, /speckit-clarify, /speckit-plan, /speckit-checklist, /speckit-tasks, /speckit-analyze, /speckit-implement, and /speckit-converge. Invocation syntax varies by integration.

### Selected multi-agent setup

The project owner selected the following working agents:

| Agent | Spec Kit integration key | Generated location / invocation |
|---|---|---|
| ChatGPT (this assistant) | No dedicated native ChatGPT key | Uses repository guidance (AGENTS.md and project skills) and shared Spec Kit artifacts; no native adapter is claimed. |
| DeepSeek Harness | dsh | .dsh/skills/speckit-<command>/SKILL.md; invoke generated skills in DeepSeek Harness. |
| Claude Code | claude | .claude/skills/speckit-<command>/SKILL.md; invoke /speckit-<command>. |
| Qwen Code | qwen | .qwen/commands/; invoke the documented dotted command form, e.g. /speckit.specify. |

Official Spec Kit integration directory:
https://github.github.com/spec-kit/integrations/index.html

Official integration guides:
- DeepSeek Harness: https://github.github.com/spec-kit/integrations/dsh.html
- Claude Code: https://github.github.com/spec-kit/integrations/claude.html
- Qwen Code: https://github.github.com/spec-kit/integrations/qwen.html

**ChatGPT versus Codex:** the official Spec Kit catalog lists Codex CLI as a separate integration (codex), not as a generic ChatGPT integration. We will not install codex unless the owner specifically chooses OpenAI Codex CLI as an additional coding agent. ChatGPT can still participate using checked-in project instructions, skills, specifications, and review artifacts.

The three selected native integrations above are declared multi-install safe by their current Spec Kit integration guides and use distinct agent-specific locations. Re-check the current guides and the CLI integration list before installation because upstream support can change.

### Adoption in this existing repository

The repository already contains a project constitution at .specify/memory/constitution.md. Preserve it as an owner-reviewable baseline. Its status remains **Draft — requires project-owner ratification**; setup must not silently ratify or rewrite it.

Official existing-project guide:
https://github.com/github/spec-kit/blob/main/docs/how-to/existing-projects.md

Use agent-neutral shared scaffolding first, then install the three selected integrations. The intended PowerShell sequence, to be run from the Zelo repository root on a dedicated adoption branch, is:

    uv tool install specify-cli
    specify version
    specify init --here --force --integration none --script ps
    specify integration list
    specify integration install dsh
    specify integration install claude
    specify integration install qwen
    specify integration status

This is a proposed local runbook, **not a claim that the CLI has already been installed or executed**. ChatGPT is intentionally not represented by a fabricated integration key.

Before running:
1. Confirm the adoption branch and clean working tree; record the starting commit.
2. Preserve the current constitution and all existing .agents/skills/ files.
3. Review the exact Specify CLI version and supported integration list.
4. Run initialization only in the Zelo repository root.
5. Install integrations one at a time, checking the result after each operation.
6. Inspect the complete diff, especially .specify/, .dsh/, .claude/, .qwen/, generated scripts, templates, and configuration.
7. Reject or revert unrelated changes, generated event hooks, automatic capture, or permission-expanding automation that has not been separately approved.
8. Confirm the constitution content and draft status are unchanged. Record generated-file hashes and the final CLI version.

The --force flag is needed by the documented existing-project initialization flow and can overwrite conflicting managed files. Use it only after preserving the baseline; do not run it from main or against an unpreserved working tree. Upstream documentation describes preservation of an existing constitution, but verify the actual output from the exact CLI version used.

Official references:
- https://github.com/github/spec-kit/blob/main/docs/installation.md
- https://github.com/github/spec-kit/blob/main/docs/upgrade.md
- https://github.com/github/spec-kit/blob/main/docs/integrations/cli.md

### Hooks and automatic behavior

For the first adoption, do not enable native runtime events, hooks, automatic session capture, or unattended workflow dispatch. The initial goal is only to make specification commands available to the three selected agents. Evaluate event hooks and automated dispatch separately after reviewing permissions, data flows, and failure behavior. Do not add flags that bypass workspace trust, tool approval, or permission prompts.

### Recommended Zelo flow

For a production-bound feature:
1. /speckit-constitution — maintain project guardrails.
2. /speckit-specify — define one bounded feature or research deliverable.
3. /speckit-clarify — resolve material ambiguity.
4. /speckit-plan — design the approach and architecture.
5. /speckit-checklist — validate domain-specific requirements.
6. /speckit-tasks — create reviewable tasks.
7. /speckit-analyze — check consistency and constitution compliance.
8. Owner approval gate — explicitly authorize implementation.
9. /speckit-implement — implement only the approved scope.
10. /speckit-converge — validate completion and remaining gaps.

For research-only tasks, stop after producing the research specification, plan, and evidence report. Do not invoke implementation merely to complete a workflow sequence.

## 2. Project Agent Skills

Project-authored skills live in .agents/skills/ and follow the Agent Skills format: each skill is a directory containing a SKILL.md with YAML frontmatter (name and description) followed by instructions.

Current Zelo skills:
- zelo-privacy-research — research questions, hypotheses, methods, evidence, and limitations.
- zelo-platform-feasibility — Android/iOS capability analysis without assuming privileged access.
- zelo-evidence-audit — baseline, acceptance criteria, reproducibility, and verdict discipline.
- zelo-ai-memory — safe, optional use of persistent developer-agent memory.

These are guidance files for compatible agents; they do not install an agent, run commands, or grant access to tools by themselves. Spec Kit generated skills are separate from these project-authored skills; do not overwrite or merge them without review.

## 3. ai-memory (akitaonrails) — optional developer tooling

Reference project: https://github.com/akitaonrails/ai-memory

ai-memory is a separate long-term memory and cross-agent handoff system. Its documented design includes lifecycle capture, project-scoped memory, Markdown knowledge pages, SQLite-backed retrieval, and Agent Skills routing. It is not a Zelo dependency and must never become part of the end-user privacy product without a separate architecture and privacy decision.

Read docs/AI_MEMORY.md before installing or enabling it. The current decision is to defer installation, hooks, MCP servers, and automatic capture pending a dedicated privacy/security evaluation.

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
- Spec Kit integration directory: https://github.github.com/spec-kit/integrations/index.html
- Agent Skills format: https://github.com/microsoft/skills
- ai-memory: https://github.com/akitaonrails/ai-memory
