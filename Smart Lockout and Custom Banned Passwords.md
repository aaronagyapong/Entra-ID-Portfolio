# Entra-ID-Portfolio

# Smart Lockout and Custom Banned Passwords

## Objective

Demonstrate Microsoft Entra ID's password protection controls — smart lockout tuning and a custom banned-password list — to reduce exposure to password-spray and brute-force attacks.

## Scenario

Default lockout settings are a reasonable starting point but not tenant-specific, and the global banned-password list doesn't know about organization-specific terms employees are likely to reuse in a password (team names, product names, local sports references, etc.). Tightening lockout thresholds and adding a custom banned list closes both gaps.

## Actions Performed

- Navigated to Microsoft Entra ID → Authentication methods → Password protection
- Reduced the **Lockout threshold** from 10 to 5 failed attempts before an account locks
- Increased the **Lockout duration** from 120 to 300 seconds
- Enabled **Enforce custom list** under Custom banned passwords
- Populated the custom banned password list with a generic set of lab-appropriate entries and saved the policy

## Skills Demonstrated

- Account lockout policy tuning
- Password-spray and brute-force mitigation
- Custom banned-password list administration
- Microsoft Entra ID authentication methods policy

## Tools Used

- Microsoft Entra ID — Authentication methods → Password protection

# Screenshots

### Smart Lockout and Custom Banned Password List

<img width="1202" alt="Smart lockout threshold and duration with a custom banned password list enabled" src="screenshots/password-protection-01-lockout-banned-list.jpg" />
