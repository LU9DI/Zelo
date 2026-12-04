# Zelo Project Constitution

**Status:** Draft — requires project-owner ratification  
**Version:** 0.1.0-draft  
**Scope:** Research, architecture, implementation, testing, and public documentation for Zelo.

This constitution records proposed project guardrails derived from the current README and project direction. It is not considered ratified until the project owner explicitly approves it.

## 1. Privacy is the primary product objective

Zelo exists to reduce unnecessary collection, exposure, tracking, and profiling of personal information. Sensitive information and ordinary signals that become revealing when combined are both in scope.

## 2. User control and informed consent

Protection must be configurable and understandable. Users should be able to enable or disable supported categories of protection and understand the likely effect and compatibility trade-offs. No silent high-impact behavior changes.

## 3. Minimize data at the point of exposure

Prefer not to collect or disclose unnecessary information. Investigate minimization, precision reduction, contextual pseudonyms, and selective restrictions only where a legitimate technical control point exists and essential semantics are preserved.

## 4. Respect platform and cryptographic boundaries

Do not assume unrestricted access to other applications. Do not rely on root, jailbreak, private APIs, TLS interception, certificate substitution, or weakening end-to-end encryption as a product strategy. Android and iOS capabilities must be evidenced separately.

## 5. Compatibility and safe failure

Preserve essential workflows such as identity verification, payments, messaging, calls, notifications, and navigation. When a transformation cannot be shown to be safe, prefer a conservative no-op or explicitly approved fallback over corrupting application behavior.

## 6. Local-first and no mandatory commercial dependency

The intended core product must remain free and open source, with no mandatory subscription, account, proprietary cloud, or telemetry. Any proposed exception requires explicit owner approval and a documented privacy analysis. The project license remains undecided until explicitly selected.

## 7. Deterministic and explainable enforcement

AI may support classification, research, and recommendations. Security-sensitive enforcement decisions must be deterministic, reviewable, testable, and explainable. Do not let an LLM silently override policy.

## 8. Evidence before claims

Distinguish goals from implemented capabilities. Every technical claim must be supported by reproducible evidence or clearly labeled as a hypothesis. Do not claim anonymity, universal protection, or universal compatibility.

## 9. Security engineering is mandatory

Use threat modeling, least privilege, secure key management, authenticated updates, dependency review, adversarial testing, and independent review appropriate to the risk. Do not place secrets or sensitive user data in logs, tests, fixtures, or developer memory.

## 10. Research and implementation are separate gates

Research must define hypotheses, methods, platform scope, measurable outcomes, limitations, and acceptance/rejection criteria. Implementation begins only after the owner approves a bounded specification and plan.

## 11. Public development and reproducibility

Keep design decisions and limitations reviewable. Use focused changes, isolated branches, reproducible commands, test evidence, and explicit status labels. No deployment, release, or direct-main implementation without authorization.

## 12. Governance

This draft may be amended only through a documented proposal and explicit project-owner approval. Until ratified, it is a proposed baseline, not an assertion of formal approval.

---
**Ratification:** Pending  
**Last reviewed:** 2026-12-04
