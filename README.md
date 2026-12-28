# Wazuh SIEM Monitoring Lab

A self-contained security monitoring lab built on Wazuh: 14 custom detection
rules, simulated attacks, and an analyst triage guide - all run against my
own VMs. Built this as a hands-on demonstration of detection engineering and
incident triage.

> All attacks in this lab are simulated against hosts I own, in an isolated
> NAT network, for learning and demonstration only.

## Why I built this

I'm a cybersecurity student who wanted a solid, in-depth understanding of cyberattacks from all perspectives: attack, defense, and system monitoring. This project was my way of not only testing out my Linux admin skills, but also figuring out how to use attack tools like hydra and nmap on Kali, as well as remote SSH connectivity between VMs. This project was one small step towards a deeper perspective on how real-world cyberattacks are conducted, how they present themselves, and how to identify and defend against them.

## Architecture

| Host | IP | Role |
|---|---|---|
| `funnyserver01` | 192.168.50.10 | Wazuh manager + indexer + dashboard (all-in-one) |
| `ubuntu-01` | 192.168.50.11 | Monitored endpoint (Wazuh agent) |
| `kali` | 192.168.50.129 | Attacker host (simulated malicious actor) |

Run on an isolated VMware NAT network (`192.168.50.0/24`). Agent ships logs to the
manager; detections surface in the dashboard, and are reachable from the host
browser at `https://192.168.50.10`.

Wazuh **4.14.12** (chosen over 5.0 deliberately, since 5.0 replaced the rule
engine and will not load 4.x custom rules).

## Detection coverage

Custom rules live in `manager/lab_rules.xml` (IDs 100000+); 5763 is a
built-in Wazuh rule shown for contrast.

| Rule | Detects | MITRE | Level |
|---|---|---|---|
| 5763 (built-in) | SSH brute force — burst (8 fails / 120s) | T1110 | 10 |
| 100100 | SSH brute force — slow/low | T1110 | 10 |
| 100110 | Single blocked port hit (atom) | T1046 | 8 |
| 100111 | Port scan — 6+ ports / 60s from one IP | T1046 | 10 |
| 100120 | Non-sudoer invoking sudo | T1548.003 | 10 |
| 100121 | Root shell / `/etc/shadow` read via sudo | T1548.003 | 12 |
| 100122 | `/etc/sudoers` modified (FIM) | T1548.003 | 12 |
| 100130 | New local user created | T1136.001 | 12 |
| 100131 | New **UID-0** account (second root) | T1136.001 | 14 |
| 100132 | User added to `sudo` group | T1098 | 12 |
| 100133 | `authorized_keys` modified (FIM) | T1098.004 | 12 |

A custom decoder (`manager/lab_decoders.xml`) parses UFW firewall blocks
from journald. Stock Wazuh doesn't decode those, so the port-scan rules
depend on it.

## Screenshots

![Threat Hunting dashboard overview](screenshots/01-dashboard-overview.png)
*Dashboard — alert volume, severity breakdown, and MITRE ATT&CK techniques across the lab.*

![Custom detections at level 10 and above](screenshots/02-lab-detections.png)
*All custom rules firing (rule.level >= 10), including the critical UID-0 account — rule 100131, level 14.*

![UFW block events, the atom rule](screenshots/03-portscan-atoms.png)
*The atom: 395 individual UFW-blocked port hits from the attacker (rule 100110).*

![Port scan correlation alert](screenshots/04-portscan-correlation.png)
*The correlation: those 395 blocks collapse into a single port-scan alert (rule 100111).*

![SSH brute force detection](screenshots/05-ssh-brute-force.png)
*SSH brute force — repeated auth failures escalate to rule 5763.*


## Attacks simulated

- **SSH brute force** — `hydra` against ubuntu-01 (→ 5763 / 100100)
- **Port scan** — `nmap` from Kali (→ 100110 / 100111)
- **Privilege escalation** — sudo abuse, shadow read (→ 100120 / 100121)
- **Persistence** — rogue user, UID-0 account, sudo-group add, sudoers and
  `authorized_keys` tampering (→ 100122, 100130–100133)

## Incident triage

Per-alert response playbooks are in [`triage/`](triage/) — one note per
alert type, each covering what it means, what triggered it, the MITRE
technique, how to tell true from false positive, and first response steps.

## Repo layout

\```
wazuh-siem-lab/
├─ manager/          # custom detection content
│  ├─ lab_rules.xml
│  ├─ lab_decoders.xml
│  └─ agent.conf     # centralised FIM config pushed to the agent group
├─ triage/           # per-alert response playbooks
├─ docs/             # build blueprint
├─ screenshots/      # dashboard evidence
├─ .gitignore
└─ README.md
\```

## Reproduce

Full build steps are in [`docs/blueprint.md`](docs/blueprint.md). In short:
deploy Wazuh all-in-one on the server, enrol the agent, drop the files from
`manager/` into `/var/ossec/etc/` on the manager, restart `wazuh-manager`,
then run the attacks from Kali and watch the alerts in the dashboard.

## Notes / future work

- Single endpoint for the MVP; the agent-group + centralised `agent.conf`
  setup scales to many endpoints without per-host config.
- Active response (auto-blocking on brute force) and Sentinel-Linux audit
  integration are scoped but deferred.
- The ruleset also includes a Sentinel-Linux integration chain (rules100200–100203) that ingests findings from my own Linux audit tool (github.com/Thunderk3g/sentinel-linux) and escalates high-severity failures. The rules are written and in place; wiring Sentinel in as a live data source is the next iteration.

## Acknowledgements

Built and tested by me on my own infrastructure. I used Claude as an
assistant for drafting documentation and talking through rule design;
all detection rules, attack simulations, and validation were implemented
and verified by hand in the lab.