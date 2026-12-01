# Entra-ID-Portfolio

# Self-Service Password Reset (SSPR)

## Objective

Demonstrate configuration of Self-Service Password Reset in Microsoft Entra ID to reduce help-desk password-reset load while keeping the reset flow itself secure.

## Scenario

Password reset tickets are a steady source of help-desk volume. SSPR lets users reset their own password after proving their identity through one or more registered authentication methods, without an admin in the loop — as long as the policy requires enough verification to prevent a weak reset path from becoming an account-takeover path.

## Actions Performed

- Navigated to Microsoft Entra ID → Password Reset
- Found SSPR scoped to **Selected** (a single group) and changed the scope to **All**, enabling self-service reset tenant-wide
- Saved the updated scope
- Increased **Number of methods required to reset** from 1 to 2, requiring two independent authentication methods before a reset is allowed
- Saved the updated authentication-methods policy

## Skills Demonstrated

- Self-service identity administration
- Authentication method policy design
- Balancing help-desk cost reduction against account-recovery security
- Microsoft Entra ID administration

## Tools Used

- Microsoft Entra ID — Password Reset (SSPR)

# Screenshots

### SSPR Enabled for All Users

<img width="1202" alt="SSPR scope changed from Selected to All" src="screenshots/sspr-01-enabled-all-users.jpg" />

### Number of Authentication Methods Required

<img width="1202" alt="SSPR policy requiring 2 authentication methods to reset" src="screenshots/sspr-02-auth-methods-required.jpg" />
