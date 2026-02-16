# Purple Team Lab – Day 3: Hardening & Blue Team Improvements

## Objective
Strengthen the security posture of linux-prod-01 by applying SSH hardening controls and deploying runtime security tooling to reduce attack surface and prepare the host for detection and monitoring.

---

## Baseline SSH Configuration (Before Hardening)

The current SSH configuration on linux-prod-01 was reviewed to establish a baseline prior to applying Blue Team hardening measures.

### Screenshot
![SSH Baseline Config](screenshots/ssh-config-day3.png)

---

## Hardening Change #1 – Disable Root SSH Login

**Action:**  
Set `PermitRootLogin no` in `sshd_config`.

**Purpose:**  
Prevents direct remote root login, reducing brute-force and credential compromise risk.

---

## Hardening Change #2 – Restrict SSH Access

**Action:**  
Added `AllowUsers analyst`.

**Purpose:**  
Limits SSH access to a single approved account.

---

## Hardening Change #3 – Enforce Modern Cryptography

**Action:**  
Configured modern KEX, Cipher, and MAC algorithms.

**Purpose:**  
Removes legacy cryptography and prevents downgrade attacks.

---

## Hardening Change #4 – Disable Password Authentication

**Action:**  
Set `PasswordAuthentication no`.

**Purpose:**  
Eliminates password-based SSH attacks and enforces key authentication.

---

# 🔎 Configuration Verification & Proof of Change

## Pre-Change Backup
![SSHD Backup](evidence/day3-sshd-backup.png)

---

## Runtime Configuration – Before
`sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|allowusers"`

![Runtime Before](evidence/day3-runtime-before.png)

---

## Edited sshd_config
![Config Edited](evidence/day3-config-edited.png)

---

## Syntax Validation
`sudo sshd -t`

![Syntax Check](evidence/day3-sshd-syntax-check.png)

---

## Service Restart Validation
`sudo systemctl status ssh`

![SSH Restarted](evidence/day3-ssh-restarted.png)

---

## Runtime Configuration – After
![Runtime After](evidence/day3-runtime-after.png)

---

## Configuration Diff (Before vs After)
`diff -u /tmp/sshd_config_before /tmp/sshd_config_after`

![Config Diff](evidence/day3-sshd-diff.png)

---

# 🛡️ Falco Runtime Security Setup

Falco was installed to provide kernel-level runtime threat detection.

**Verification:**  
Falco confirmed running under the modern BPF engine.

![Falco Status](screenshots/falco-status-day3.png)

---

# 📦 Centralized Logging – Filebeat Installation

Filebeat was installed and configured to collect:

- `/var/log/syslog`
- `/var/log/auth.log`

Logs are forwarded securely to Elasticsearch.

**Verification:**  
Service status confirmed active via `systemctl status filebeat`.

![Filebeat Status](screenshots/filebeat-status-day3.png)

---

## ✅ Validation Outcome

- Root login disabled  
- Password authentication disabled  
- SSH restricted to authorized user  
- Configuration syntax validated  
- Service restarted successfully  
- Runtime configuration verified  
- Falco running for runtime detection  
- Filebeat running for centralized logging  

Day 3 hardening successfully reduced attack surface and established baseline monitoring.