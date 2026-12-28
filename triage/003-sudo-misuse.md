# Triage: Sudo Misuse (rules 100120 (L10) / 100121 (L12))

**Target:** ubuntu-01 (192.168.50.11)
**Severity:** High/Critical (rule level 10/12)

## 1. What it means
Someone is attempting privilege escalation via sudo - either through unauthorized sudo
use, or carrying out sensitive actions after gaining root access.

## 2. What triggered it
- **100120** (custom): a non-sudoer invoking sudo.
- **100121** (custom): a sudo session reading /etc/shadow, or spawning a root shell.

## 3. MITRE ATT&CK
- **T1548.003 — Abuse Elevation Control Mechanism: Sudo** 

## 4. True positive vs false positive
**Real attack if:**
- A service account or an unexpected user is escalating privilege.
- Sensitive-file access with no authorized reason. 

**Benign if:**
- Sudo use can be mapped to a routine admin task that you can tie directly to a person, or a change ticket.

Deciding question: *is this user/account authorized to execute sudo commands, and did it successfully view, access or modify root-owned files?*

## 5. First response
1. Confirm who the user is, and whether sudo access was expected or not.
2. If it is an unexpected / unauthorized user, suspend the account and review /etc/sudoers. 
