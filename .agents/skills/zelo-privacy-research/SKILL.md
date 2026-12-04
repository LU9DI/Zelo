---
name: zelo-privacy-research
description: Research privacy-protection ideas for Zelo. Use when evaluating data exposure, collection, tracking, profiling, minimization, pseudonymization, or privacy technologies before implementation.
---

# Zelo Privacy Research

## Required method

1. Read the current README, constitution, related specifications, and decision records.
2. State the research question and why it matters to Zelo.
3. Separate established facts, platform/documentation claims, measured results, assumptions, and hypotheses.
4. Define a threat model: assets, actors, trust boundaries, collection points, adversary capabilities, and out-of-scope threats.
5. Identify the actual technical control point. Do not assume Zelo can inspect another app's memory or decrypt its traffic.
6. Compare at least one safer baseline or alternative.
7. Describe user benefit, privacy risk, compatibility risk, abuse cases, and operational cost.
8. Define a falsifiable experiment with baseline, test cases, metrics, and pass/fail criteria.
9. Cite primary sources for OS/API/cryptographic claims and record versions/dates.
10. End with limitations and a recommendation: investigate, prototype candidate, reject, or insufficient evidence.

## Zelo-specific constraints

- Cover both sensitive data and ordinary signals that can enable correlation or profiling.
- Prefer minimization at the point of collection or disclosure.
- Do not equate encryption with hiding data from the intended recipient.
- Do not promise anonymity or universal prevention.
- Treat user choice and compatibility as explicit requirements.
- Do not recommend TLS MITM or weakening end-to-end encryption.

## Output

Use headings: Question, Scope, Known Facts, Hypotheses, Threat Model, Options, Experiment, Metrics, Risks, Limitations, Sources, Recommendation.
