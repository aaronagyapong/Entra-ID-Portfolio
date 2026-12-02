# Hybrid Identity and Microsoft Entra Connect (Design Only)

## Objective

Design the hybrid identity architecture that synchronizes an on-premises Active Directory with Microsoft Entra ID using Microsoft Entra Connect, and document the authentication and provisioning decisions an IAM engineer would need to make to stand it up.

## Scenario

This lab is intentionally **design-only** rather than hands-on: Microsoft Entra Connect requires an on-premises Active Directory domain controller to sync from, and no on-prem DC is reachable from this sandbox (`AGYAPONG.onmicrosoft.com` is a cloud-only Microsoft Entra tenant). Rather than fabricate a live walkthrough against infrastructure that doesn't exist, this is documented as an architecture and decision-record exercise — the same artifact an IAM engineer would produce before a hybrid identity project kicks off.

## Architecture

**Topology:** On-premises Active Directory Domain Services (AD DS) ⇄ Microsoft Entra Connect (sync server, domain-joined) ⇄ Microsoft Entra ID (cloud tenant)

**Key design decisions:**

- **Synchronization scope** — which OUs, groups, and attributes are in scope for sync (typically scoped by OU filtering to exclude service accounts, disabled accounts, and on-prem-only resources that should never reach the cloud directory)
- **Authentication method** — the three standard options, and the trade-off each represents:
  - **Password Hash Synchronization (PHS)** — simplest to operate, no on-prem dependency for sign-in, Entra ID validates a hash of the password hash; recommended default for most organizations
  - **Pass-through Authentication (PTA)** — validates credentials directly against on-prem AD via a lightweight connector agent, so passwords never leave the on-prem environment, but sign-in depends on on-prem AD availability
  - **Federation (AD FS)** — full delegation of authentication to an on-prem federation service; highest operational overhead, chosen only when a specific compliance or SSO requirement demands it
- **Seamless SSO** — pairing PHS or PTA with Seamless Single Sign-On so domain-joined devices authenticate silently without re-prompting
- **Hybrid device join** — Microsoft Entra hybrid join so on-prem domain-joined devices register as hybrid devices in Entra ID, enabling Conditional Access device-compliance checks against them
- **Password writeback** — enabling SSPR (already implemented in this portfolio's standalone SSPR lab) to write changed/reset passwords back to on-prem AD, so cloud-initiated password resets stay in sync with the source directory
- **Staging mode** — standing up a second Entra Connect server in staging mode as a warm standby/disaster-recovery path, since Entra Connect is a sync-topology single point of failure if not planned for

## Why This Matters

Most organizations — including healthcare and other regulated environments — do not start cloud-native; they extend an existing on-prem AD investment into Entra ID. The authentication-method decision (PHS vs. PTA vs. Federation) and the hybrid join / Conditional Access interaction are the two choices that most shape an organization's identity security posture, so documenting the trade-offs accurately matters as much as executing the installer.

## Skills Demonstrated

- Hybrid identity architecture design (on-prem AD ⇄ Microsoft Entra Connect ⇄ Microsoft Entra ID)
- Authentication method trade-off analysis (Password Hash Sync vs. Pass-through Authentication vs. Federation)
- Microsoft Entra hybrid join and its relationship to Conditional Access device compliance
- SSPR password writeback design
- Recognizing and transparently documenting an environment constraint (no on-prem DC available) rather than fabricating results

## Tools Referenced (Not Executed Live)

- Microsoft Entra Connect / Microsoft Entra Connect Sync
- On-premises Active Directory Domain Services
- Active Directory Federation Services (AD FS) — referenced as the federation alternative, not deployed
