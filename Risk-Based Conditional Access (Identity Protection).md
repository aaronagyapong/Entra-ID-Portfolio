# Entra-ID-Portfolio

# Risk-Based Conditional Access (Identity Protection)

## Objective

Demonstrate adaptive, risk-driven access control using Microsoft Entra ID Protection's sign-in risk signal, layered on top of standard Conditional Access.

## Scenario

Static CA rules (MFA for all users, block legacy auth) don't account for *how risky* a given sign-in looks — an impossible travel pattern, an anonymized IP, or a leaked-credential match. Entra ID Protection scores each sign-in's risk level, and a dedicated Conditional Access policy can act on that score directly.

## Actions Performed

- Created a new Conditional Access policy, **Risk-Based CA - Sign-in Risk**, targeting All users and All resources
- Enabled the **Sign-in risk** condition and configured it to apply on **High** and **Medium** risk sign-ins (confirmed via the policy's "2 included" risk-level summary)
- Set the grant control to **Require multifactor authentication**
- Excluded the current admin account from the policy to avoid a lockout while authoring it
- Enabled the policy (On) and confirmed successful creation in the Conditional Access policy list

## Skills Demonstrated

- Microsoft Entra ID Protection / risk-based Conditional Access
- Adaptive authentication based on sign-in risk level
- Identity threat detection concepts (impossible travel, anonymous IP, leaked credentials)
- Conditional Access policy authoring with risk conditions

## Tools Used

- Microsoft Entra ID Protection
- Microsoft Entra ID — Conditional Access

# Screenshots

### Risk-Based Conditional Access Policy Configuration

<img width="1202" alt="Conditional Access policy with Sign-in risk condition set to High and Medium" src="screenshots/identity-protection-01-risk-based-ca.jpg" />
