---
name: zelo-evidence-audit
description: Audit Zelo research, specifications, implementation claims, tests, or release-readiness using reproducible evidence and explicit gates.
---

# Zelo Evidence Audit

## Audit protocol

1. Record repository, branch, starting commit, and working-tree status.
2. Confirm the requested scope and what is explicitly out of scope.
3. Translate requirements into individually testable criteria.
4. Identify authoritative evidence and its provenance.
5. Run only authorized, bounded commands. Do not deploy, publish, or mutate unrelated state.
6. Preserve exact commands, exit codes, relevant output, artifact paths, and hashes when applicable.
7. Distinguish PASS, FAIL, PARTIAL, BLOCKED, NOT RUN, and NOT APPLICABLE.
8. Missing evidence is not a pass. A sample is not proof of full coverage.
9. Verify that documentation claims do not exceed tested behavior.
10. Report residual risks, unverified assumptions, and the next decision gate.

## Required report

- Verdict
- Scope and exclusions
- Baseline identity
- Requirements and evidence matrix
- Commands and results
- Reproducibility details
- Findings by severity
- Limitations and residual risks
- Recommended next gate

Do not alter the audited baseline while auditing it. Use a separate remediation branch if changes are later authorized.
