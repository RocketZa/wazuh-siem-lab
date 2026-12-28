# Triage: SSH Brute Force (rules 5763 / 100100)

**Target:** ubuntu-01 (192.168.50.11)
**Severity:** High (rule level 10)

## 1. What it means
Someone is trying many passwords against the SSH service in a short
window — an automated attempt to guess valid credentials and get a shell.

## 2. What triggered it
- **5763** (Wazuh built-in): 8+ failed SSH authentications from the same
  source IP within 120 seconds.
- **100100** (custom): a slower pattern — ~12 failed attempts from one IP
  spread over roughly an hour — to catch deliberate "low and slow" brute forcing 
  that tries to stay under rule 5763's burst threshold.

Source: `sshd` authentication-failure events from the agent's auth log.

## 3. MITRE ATT&CK
- **T1110 — Brute Force** (T1110.001, Password Guessing)

## 4. True positive vs false positive
**Real attack if:**
- The source IP is unknown/external or another lab host with no reason to
  log in here (e.g. 192.168.50.129 = Kali).
- High volume, cycling through many usernames (root, admin, test…).
- A success (`5715`) follows from the same IP → treat as compromise.

**Benign if:**
- A known admin mistyped their password a few times, then succeeded.
- An app or cron job retried a stale credential (same username, IP you
  recognise).

Deciding question: *does this source IP have any legitimate reason to
authenticate here, and did a success follow?*

## 5. First response
1. Note the source IP (`data.srcip`) and the targeted usernames.
2. Check for a `5715` (auth success) from the same IP. If present →
   escalate to active-compromise and isolate the host.
3. If no success and the IP is hostile → block it
   (`sudo ufw deny from <ip>`; fail2ban would automate this).
4. Verify the targeted account(s) still have strong credentials; rotate
   if there's any doubt.
5. Record the IP and watch for follow-on attempts from it or nearby
   addresses.