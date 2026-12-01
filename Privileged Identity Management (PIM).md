# Entra-ID-Portfolio

# Privileged Identity Management (PIM)

## Objective

Demonstrate just-in-time privileged access using Microsoft Entra ID Privileged Identity Management (PIM) — granting an eligible (not standing) assignment to a directory role, activating it on demand with justification, and deactivating it once the work is done.

## Scenario

Standing admin privileges are a persistent attack surface — a compromised account with a permanent Global Administrator or Security Administrator assignment is compromised at that privilege level around the clock. PIM instead lets an admin be *eligible* for a role and only hold the active privilege for a limited, justified, auditable window.

## Actions Performed

- Navigated to Microsoft Entra ID → Privileged Identity Management → Microsoft Entra roles → Roles
- Created a new role assignment for the **Security Administrator** role, assignment type **Eligible**, duration **Permanently eligible**
- Confirmed the eligible assignment succeeded in the PIM roles list
- Opened **My roles** and selected **Activate** on the newly eligible Security Administrator role
- Supplied an activation **reason** (required for audit) and an activation duration, then submitted the activation request
- Confirmed all three activation stages completed successfully and the role moved into **Active assignments** with state **Activated**
- Deactivated the active assignment once the activation was documented, returning the role to eligible-only status rather than leaving standing active privilege in place

## Skills Demonstrated

- Just-in-time (JIT) privileged access administration
- Microsoft Entra ID Privileged Identity Management (PIM)
- Eligible vs. active role assignment lifecycle
- Activation justification / audit trail practices
- Privileged access hygiene (deactivating access once it's no longer needed)

## Tools Used

- Microsoft Entra ID — Privileged Identity Management (PIM)
- Microsoft Entra roles (directory roles)

# Screenshots

### Eligible Assignment Setup

<img width="1202" alt="Creating an eligible Security Administrator assignment in PIM" src="screenshots/pim-01-eligible-assignment-setup.jpg" />

### Activation Request

<img width="1202" alt="PIM activation request with duration and justification" src="screenshots/pim-02-activation-request.jpg" />

### Activation Completed Successfully

<img width="1202" alt="PIM activation stages all completed successfully" src="screenshots/pim-03-activation-success.jpg" />

### Active Role State

<img width="1202" alt="Security Administrator role showing as Activated under Active assignments" src="screenshots/pim-04-active-role-state.jpg" />
