# Triage: Rogue Account (rules 100130 (L12) / 100131 (L14) / 100132 (L12))

**Target:** ubuntu-01 (192.168.50.11)
**Severity:** Critical (rule level 12/14)

## 1. What it means
An attacker is creating a foothold account, i.e. a backdoor login for persistent access even after password and/or policy change, often with admin rights.

## 2. What triggered it
- **100130** (custom): fires when a new local user account is created on the host (useradd), flagging a potential attacker foothold.
- **100131** (custom): a new UID 0 account is created on the host, indicating a second root user.
- **100132** (custom): a user added to the sudo group. 

## 3. MITRE ATT&CK
- **T1136.001 - Create Account: Local Account**
- **T1098 - Account Manipulation** (the privilege grant)

## 4. True positive vs false positive
**Real attack if:**
- An account is created outside any process - espcially with UID 0, which almost never has a legitimate reason to appear. 
- An existing account was suddenly added to sudo outside any change window. 

**Benign if:**
- The account is created for a real onboarding, linked to a legitimate ticket or change window. 

Deciding question: *does this account have any legitimate reason to be added locally, and is it authorized to be in the sudo group?*

## 5. First response
1. Disable the account immediately (treat UID 0 as an active compromise).
2. Find out how the account was created.
3. Hunt for related persistence.
