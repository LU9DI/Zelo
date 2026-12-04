# Zelo

**Your privacy. Your control.**

Zelo is an open-source project exploring practical ways to reduce unnecessary personal-data collection, cross-app tracking, and the exposure of sensitive information—while preserving the everyday functionality people expect from their devices.

The project is intended to be free to use, publicly developed, and distributed through GitHub. Its long-term goal is to give people meaningful, understandable control over what information apps and companies can access or learn about them.

> **Project status: Early research and planning.** Zelo is not yet a released privacy product. The capabilities described below are goals and areas of investigation, not claims about features that are already implemented.

---

## Why Zelo?

Apps and online services may collect more information than is necessary to provide a service. Individual data points can also become more revealing when combined: device identifiers, location patterns, browsing activity, app usage, and other signals may be used to recognize people, build profiles, or correlate activity across services.

Some information is directly sensitive, such as precise location, contacts, financial or health-related information. Other information may appear harmless on its own but become sensitive when aggregated or linked.

Zelo aims to address **both**:

- **Sensitive-data exposure:** reduce unnecessary access to information that can directly affect a person's privacy, safety, or identity.
- **Excessive collection and profiling:** reduce the accumulation and correlation of ordinary data that can reveal habits, interests, routines, and personal characteristics.

People should be able to choose which protections they want, understand what each setting does, and adjust them to suit their needs.

## Vision

Build a privacy-protection tool that works locally on the user's device, is transparent about its behavior, and interferes as little as technically possible with the apps people rely on.

Zelo's guiding objective is:

**Maximum practical privacy protection with minimum disruption to app functionality.**

This is an engineering objective, not a promise that every app will work perfectly or that all data collection can be prevented on every platform.

## Principles

1. **User choice** — protection settings should be understandable and configurable. Users should be able to enable sensitive-data protections, broader anti-profiling protections, or both.
2. **Privacy by design** — process information locally whenever practical and avoid collecting personal data about users.
3. **Data minimization** — favor sharing less information over collecting more information and trying to secure it later.
4. **Compatibility first** — avoid breaking app features, authentication, messaging, payments, notifications, or other essential workflows.
5. **Transparency** — explain what a protection does, what it cannot do, and why a decision was made.
6. **Open source** — make the source code and technical decisions available for public inspection.
7. **No mandatory commercial dependency** — the project is intended to remain free and must not require a paid account, subscription, or proprietary cloud service for its core purpose.
8. **Security over claims** — use established standards, threat modeling, testing, and independent review rather than promising absolute protection.

## What Zelo is intended to protect

The research will consider several categories of data and signals:

| Area | Examples | Intended protection |
| --- | --- | --- |
| Identity and device identifiers | Advertising IDs, persistent identifiers, device fingerprints | Reduce unnecessary identification and cross-service correlation where the platform allows it |
| Location and movement | Precise location, location history, recurring routes | Limit precision or access when a less precise result is sufficient |
| Personal information | Contacts, account details, and other personal attributes | Reduce unnecessary access and exposure |
| Sensitive information | Health-related, financial, biometric, and other high-impact information | Apply stronger, user-configurable safeguards where technically possible |
| Behavioral signals | App activity, browsing patterns, usage times, and preferences | Reduce excessive collection and profiling |
| Network and tracking metadata | DNS requests, known tracking endpoints, and connection metadata | Improve visibility and provide selective controls within platform limits |
| Combined data | Seemingly ordinary signals that become revealing when linked | Reduce unnecessary aggregation and correlation |

The exact data that can be observed or controlled depends on the operating system, permissions, app design, and technical access available to Zelo.

## How Zelo may work

Zelo is investigating a layered design. The architecture is still under research and may change as platform constraints and experiments become better understood.

### 1. Exposure analysis

Identify privacy-relevant data and signals that the operating system makes available to the app. Classify potential exposure by data type, context, and likely purpose where that purpose can be established.

### 2. User-configurable protection policies

Allow people to choose protection levels and categories. The intended model includes separate controls for:

- Sensitive personal data.
- Broader collection, tracking, and behavioral profiling.
- Specific protections such as location precision or identifier exposure, where supported.

Settings should explain their effects and compatibility trade-offs. Zelo should not silently change important app behavior.

### 3. Data minimization and transformation

Investigate techniques such as:

- **Minimization:** avoid exposing information that is not needed.
- **Generalization:** reduce precision, for example by using an approximate location when exact coordinates are unnecessary.
- **Pseudonymization and contextual identifiers:** use different identifiers in supported contexts to make cross-service correlation harder.
- **Selective controls:** limit certain forms of access or network activity when doing so is safe and compatible.

These techniques are not universal substitutes for real identity or application data. They can only be applied when Zelo has a legitimate technical point of control and the transformed information remains useful to the app.

### 4. Cryptographic protection

Investigate modern cryptography to protect Zelo-managed data, keys, mappings, updates, and communications between components under its control.

Post-quantum cryptography may be used where appropriate. It is a complementary security layer: encrypting a connection does **not** prevent a service from reading information that the service must receive and decrypt.

### 5. Compatibility and safety validation

Before applying a transformation or restriction, evaluate whether it could interfere with essential functionality. When safety or compatibility cannot be established, the system should prefer a conservative behavior and clearly explain the limitation.

### 6. Local transparency

Provide understandable explanations of detected exposure, active protections, user choices, and known limitations. The dashboard should help people make informed decisions rather than overwhelm them with technical alerts.

## Important technical limitations

Zelo is being designed around real operating-system capabilities—not assumptions about unrestricted access to other apps.

- A local VPN or network extension can provide certain network-level visibility and controls, but it generally cannot inspect or rewrite arbitrary data inside another app's HTTPS or end-to-end encrypted traffic.
- Replacing an identifier inside an app's encrypted request may require cooperation from the app, its SDK, its protocol, or the operating system.
- Some services genuinely need particular information—for example, a bank may need to verify a customer's identity, and a navigation app may need location data.
- Android and iOS expose different APIs and impose different restrictions. A capability available on one platform may be unavailable or substantially more limited on the other.
- Fingerprinting can combine many signals. Changing one identifier does not guarantee that a person cannot be recognized.
- No tool can guarantee that every company, app, or third party will stop collecting information.

Zelo will document these limits and avoid presenting partial protections as complete anonymity or guaranteed prevention.

## Platform strategy

Zelo's intended scope is cross-platform, but the implementation must respect each operating system's security model.

| Platform | Research direction |
| --- | --- |
| Android | Evaluate supported APIs, permission controls, local network filtering, and other capabilities available without root access |
| iOS | Evaluate supported privacy controls and Network Extension capabilities, including their entitlement and distribution constraints |
| Shared core | Investigate portable, auditable components for policy evaluation, data classification, and cryptographic operations |

The order of platform development will be determined by research results. Cross-platform does not mean that every feature will be identical on Android and iOS.

## Research roadmap

The project will progress through evidence-based stages. A roadmap item is a research objective, not a statement that the capability is already available.

- [ ] **R1 — Platform feasibility:** document what Android and iOS allow without root, jailbreak, or modifications to third-party apps.
- [ ] **R2 — Data and exposure model:** define data categories, threat scenarios, and what can actually be observed.
- [ ] **R3 — Transformation feasibility:** test minimization, generalization, and contextual pseudonyms in controlled applications.
- [ ] **R4 — Compatibility research:** measure the impact on essential app workflows and identify cases that require app or platform integration.
- [ ] **R5 — Cryptographic design:** assess secure local storage, key management, authenticated updates, and relevant post-quantum standards.
- [ ] **R6 — Local intelligence:** evaluate explainable, on-device analysis while keeping enforcement rules deterministic and auditable.
- [ ] **R7 — Security review:** establish a threat model, testing strategy, reproducible evidence, and independent review criteria.
- [ ] **R8 — Prototype decision:** publish the findings and decide whether the evidence supports a limited prototype.

No feature should be described as production-ready until it has implementation evidence, tests, documented limitations, and an appropriate security review.

## Privacy commitments

The intended project commitments are:

- No mandatory user account.
- No mandatory cloud service for core protection.
- No hidden telemetry.
- No sale or monetization of user personal data.
- Local-first processing wherever practical.
- Clear, user-controlled settings.
- Public documentation of data flows and limitations.
- Secure, verifiable software updates.
- No weakening of app encryption or bypassing of end-to-end encryption as a core protection strategy.

These are project goals that must be reflected in the eventual implementation and verified through review.

## Security

Security reports should be handled responsibly. Until a dedicated security policy is published, please do not include sensitive vulnerability details in public issues. Contact the repository maintainer privately through GitHub to coordinate disclosure.

Do not use Zelo as a substitute for the security controls provided by your operating system, apps, or service providers.

## Contributing

Zelo welcomes thoughtful discussion, technical research, documentation improvements, threat-model reviews, and reproducible experiments.

At this early stage, please:

1. Read the project goals and technical limitations above.
2. Open an issue to discuss substantial proposals before starting large changes.
3. Include platform and version details in technical reports.
4. Provide reproducible steps and distinguish measured results from assumptions.
5. Avoid claims of universal protection or compatibility without evidence.

Contribution guidelines and a formal development workflow will be added as the project matures.

## Project status

Zelo is currently in the **research and architecture definition** stage. There is no released application, stable API, or production-ready protection engine yet.

If you are exploring the project, the most useful contributions at this stage are careful research, platform feasibility findings, threat-model feedback, and testable proposals.

## License

A project license has not yet been selected. Until a license is added to this repository, do not assume that the source code is available for unrestricted reuse, modification, or redistribution.

## Development workflow and AI-agent guidance

Zelo uses a specification-first, evidence-gated workflow. Project instructions and skills for compatible AI coding agents are maintained in the repository:

- [Agent instructions](AGENTS.md)
- [Spec Kit and development workflow](docs/DEVELOPMENT_WORKFLOW.md)
- [Project constitution (draft; owner ratification pending)](.specify/memory/constitution.md)
- [Privacy research skill](.agents/skills/zelo-privacy-research/SKILL.md)
- [Platform feasibility skill](.agents/skills/zelo-platform-feasibility/SKILL.md)
- [Evidence audit skill](.agents/skills/zelo-evidence-audit/SKILL.md)
- [ai-memory evaluation and privacy safeguards](docs/AI_MEMORY.md)

[GitHub Spec Kit](https://github.com/github/spec-kit) is the proposed spec-driven development workflow. [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) is documented as optional developer tooling only; it is **not installed, not required, and not part of the Zelo application**. Automatic memory capture remains deferred pending a privacy and security review.


## Get involved

- **Repository:** https://github.com/LU9DI/Zelo
- **Issues:** https://github.com/LU9DI/Zelo/issues

---

**Zelo — Your privacy. Your control.**
