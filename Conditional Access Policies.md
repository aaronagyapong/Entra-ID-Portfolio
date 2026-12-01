# Entra-ID-Portfolio

# Conditional Access Policies

## Objective

Demonstrate Zero Trust access control in Microsoft Entra ID by building a layered set of Conditional Access (CA) policies: baseline MFA enforcement, legacy authentication blocking, location-aware risk controls, and admin session hardening — then validating the stack with the What If tool.

## Scenario

A tenant needs enforced MFA for all users, a hard block on legacy (basic) authentication protocols that can't satisfy MFA, extra scrutiny for sign-ins from outside a trusted network, and shorter session lifetimes for privileged admin accounts. Each control is implemented as its own CA policy so they can be independently enabled, tested, and audited.

## Actions Performed

- Created a Named Location (`Trusted HQ Network`) using a documentation/example IP range, to use as the "trusted" boundary for location-based policies
- Built **Require MFA for All Users** — targets All users / All cloud apps, grants access only when MFA is satisfied, current admin account excluded from the policy during setup to avoid lockout, policy enabled On
- Built **Block Legacy Authentication** — targets All users, client apps scoped to legacy authentication clients (Exchange ActiveSync clients, other clients), grant control set to Block access, policy enabled On
- Built **Require MFA from Untrusted Locations** — targets All users, condition set to locations **not** in the Trusted HQ Network named location, grant control Require MFA, policy enabled On
- Built **Sign-in Frequency - Admin Roles** — targets directory admin roles, session control set to Periodic reauthentication every 4 hours, grant control Require MFA, policy enabled On
- Ran the **What If** tool against a test identity signing in from an untrusted IP targeting Office 365 Exchange Online, and confirmed the expected policies (Require MFA for All Users, Block Legacy Authentication, Require MFA from Untrusted Locations) evaluated as applying

## Skills Demonstrated

- Zero Trust / Conditional Access policy design
- Named Locations and location-based access control
- Legacy authentication protocol blocking
- Session lifetime management for privileged roles
- Conditional Access policy simulation and validation (What If tool)
- Lockout-avoidance practices when authoring access policies (excluding the configuring admin)

## Tools Used

- Microsoft Entra ID (Azure AD) — Conditional Access
- Microsoft Entra ID — Named Locations
- Conditional Access What If tool

# Screenshots

### Require MFA for All Users

<img width="1202" alt="MFA Conditional Access policy configuration" src="screenshots/ca-01-mfa-policy-config.jpg" />

### Named Location — Trusted HQ Network

<img width="1202" alt="Named location configured with a trusted IP range" src="screenshots/ca-02-named-location.jpg" />

### Block Legacy Authentication

<img width="1202" alt="Block legacy authentication policy" src="screenshots/ca-03-block-legacy-auth.jpg" />

### Require MFA from Untrusted Locations

<img width="1202" alt="MFA required when outside the trusted named location" src="screenshots/ca-04-untrusted-location-mfa.jpg" />

### Sign-in Frequency — Admin Roles

<img width="1202" alt="Periodic reauthentication every 4 hours for admin roles" src="screenshots/ca-05-admin-signin-frequency.jpg" />

### What If Tool — Policy Evaluation Results

<img width="1202" alt="What If tool showing which policies apply to a simulated sign-in" src="screenshots/ca-06-what-if-results.jpg" />
