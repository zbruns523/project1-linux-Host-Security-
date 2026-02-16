# Purple Team Lab – Day 2: Enumeration

## Objective
Perform full service, version, script, and OS enumeration against the target Linux server to fully map the attack surface prior to hardening.

## Commands Used
`sudo nmap -sV -sC -O -p- 192.168.56.10 -oN evidence/day2-fullscan.txt`

## Findings
Day 2 — Full Enumeration & Attack Surface Mapping

1. Full Nmap Scan (Kali → Ubuntu)

Command executed (from Kali):

sudo nmap -sV -sC -O -p- 192.168.56.10 -oN evidence/day2-fullscan.txt

Findings:

Enumeration confirmed that linux-prod-01 exposes only a single network service (SSH).

Version detection identified OpenSSH 9.6p1 running on Ubuntu 24.04.

This completes the reconnaissance and attack-surface mapping phase for Day 2.

#Screenshots
### 1. Full Nmap Scan (Day 2)
![Nmap Day 2](screenshots/nmap-day2.png)