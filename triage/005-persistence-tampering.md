# Triage: Persistence / Tampering (rules 100122 (L12) / 100133 (L12))

**Target:** ubuntu-01 (192.168.50.11)
**Severity:** Critical (rule level 12)

## 1. What it means
An attacker is editing configuration files so they can maintain access after the initial break-in - the "stay resident" phase. 

## 2. What triggered it
- **100122** (custom): fires when a change is made to /etc/sudoers.
- **100133** (custom): a change is made to an authorized_keys file, caught by file-integrity monitoring. 

## 3. MITRE ATT&CK
- **T1098.004 — Account Manipulation: SSH Authorized Keys** (T1548.003 for sudoers edits.)

## 4. True positive vs false positive
**Real attack if:**
- There is an unexplained NOPASSWD sudoers entry.
- A new/unknown SSH key has been added to an authorized_keys file

**Benign if:**
- Config edits can be linked to a tracked change-management edit by a legitimate admin. 

Deciding question: *does this account have any legitimate reason to access and edit system configuration files, and are they authorized to do so?*


## 5. First response
1. Use the report_changes diff file inside Wazuh's FIM to see exactly what was added and changed
2. Revert it
3. Investigate how the account gained write access in the first place. 
