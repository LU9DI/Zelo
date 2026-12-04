---
name: zelo-platform-feasibility
description: Assess whether a proposed Zelo capability is technically possible on Android or iOS without root, jailbreak, private APIs, or modifying third-party apps.
---

# Zelo Platform Feasibility

## Required method

1. Analyze Android and iOS separately; never infer parity.
2. State OS versions, distribution channel, required entitlements, permissions, and user actions.
3. Identify the precise API and the boundary at which it operates.
4. Distinguish observation, metadata filtering, traffic blocking, payload access, and payload transformation.
5. Explicitly analyze TLS, certificate pinning, end-to-end encryption, DNS encryption, and app-specific protocols where relevant.
6. Determine whether the feature needs app/SDK cooperation, an OS entitlement, managed-device privileges, root, or jailbreak.
7. Test essential workflows and define safe fallback behavior.
8. Cite current primary platform documentation and record unresolved platform/vendor restrictions.

## Forbidden assumptions

- A local VPN can decrypt arbitrary HTTPS or E2EE payloads.
- A Network Extension can arbitrarily inspect or rewrite every iOS app request.
- Android permissions grant unrestricted access to other apps' private data.
- A different advertising identifier eliminates fingerprinting.
- A feature available on one platform automatically exists on the other.

## Verdict vocabulary

Use one of: FEASIBLE, FEASIBLE_WITH_RESTRICTIONS, NOT_FEASIBLE_WITHOUT_PRIVILEGE, REQUIRES_APP_COOPERATION, PLATFORM_DEPENDENT, or INSUFFICIENT_EVIDENCE.

Every verdict must name the exact supported scope and evidence.
