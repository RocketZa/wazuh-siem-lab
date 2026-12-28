# Triage: Port Scan (rules 100110 (L8) / 100111 (L10))

**Target:** ubuntu-01 (192.168.50.11)
**Severity:** Medium/High (rule level 8 / 10)

## 1. What it means
Someone is attempting to carry out a port scan on the target : typical phase 1 
(reconnaissance) of a cyberattack according to MITRE ATT&CK and Cyber Kill Chain 
frameworks. 

## 2. What triggered it
- **100110** (custom): multiple blocked connection attempts to distinct ports from a single source in a short window (T1046).
- **100111** (custom): UFW blocks to 6+ distinct ports from one IP in a 60s timeframe. 


## 3. MITRE ATT&CK
- **T1046 — Network Service Discovery** 

## 4. True positive vs false positive
**Real attack if:**
- an unexpected internal host (Kali, in this case) is sweeping ports it has no business touching.

**Benign if:**
- your own authorised vulnerability scanner is doing a routine check, or a monitoring health-check (document its IP for further analysis in this case).

Deciding question: *does this IP have any legitimate reason to conduct a port scan, and
is it authorized to do so?*

## 5. First response
1. Identify the source IP (`data.srcip`) and the targeted ports.
2. Decide whether it is a true reconnaissance attempt or a sanctioned scan.
3. If the IP is hostile → block it (`sudo ufw deny from <ip>`).
4. Record the IP and watch for follow-on connections to the discovered open ports. 

