# Purple Team Security Lab – End-to-End Offensive & Defensive Validation

## Project Overview

This repository documents a hands-on **Purple Team security lab** simulating a production Linux system under controlled attack conditions.

The lab follows a realistic security lifecycle:

1. Identify exposure (attacker perspective)
2. Reduce attack surface (hardening)
3. Implement logging and runtime detection
4. Validate controls with controlled adversary behavior
5. Measure measurable security improvement

All actions are evidence-backed, repeatable, and documented.

---

## Primary Objective

Demonstrate the ability to:

- Think like an attacker
- Reduce attack surface through hardening
- Validate configuration changes at runtime
- Implement centralized logging and detection
- Correlate alerts with system logs
- Communicate findings clearly

This project emphasizes **validation over assumption**.

---

## Lab Architecture

**Hypervisor:** VirtualBox  
**Network:** Isolated internal lab network  
**Target Host:** `linux-prod-01` (Ubuntu Server)  
**Attacker Host:** `kali-attacker-01` (Kali Linux)

Security tooling deployed:

- OpenSSH (hardened configuration)
- Falco (runtime detection via eBPF)
- Filebeat (log shipper)
- Elasticsearch (log indexing and search)

---

## Phase Breakdown

### Day 1 – Reconnaissance & Baseline Exposure
- Network validation
- Service discovery
- SSH reachability testing
- Baseline exposure documentation

**Result:** Confirmed SSH as the only exposed service.

---

### Day 2 – Enumeration & Attack Surface Mapping
- Full Nmap scan with OS and version detection
- Service fingerprinting
- Confirmation of minimal exposure

**Result:** Validated attack surface and justified hardening decisions.

---

### Day 3 – System Hardening & Defensive Controls
- Disabled root SSH login
- Restricted SSH access to approved user
- Enforced modern cryptography
- Disabled password authentication
- Validated changes using:
  - `sshd -t` (syntax validation)
  - `sshd -T` (runtime effective configuration)
  - Service restart verification
  - Before/after configuration diff
- Installed Falco for runtime threat detection
- Installed Filebeat for centralized logging

**Result:** Attack surface reduced and monitoring baseline established.

---

### Day 4 – Centralized Logging Validation
- Verified Filebeat ingestion
- Confirmed Elasticsearch index creation
- Authenticated and queried logs
- Validated log coverage

**Result:** Logs are searchable and securely ingested.

---

### Day 5 – Detection Engineering & Alert Validation
- Generated controlled test events
- Observed Falco alerts
- Correlated runtime alerts with centralized logs
- Evaluated signal quality

**Result:** Detection pipeline validated end-to-end.

---

### Day 6 – Incident Simulation & Analysis
- Simulated suspicious behavior
- Investigated logs and alerts
- Documented analyst workflow

**Result:** Demonstrated investigation capability.

---

### Day 7 – Security Review & Maturity Assessment
- Compared baseline vs hardened state
- Identified remaining gaps
- Documented tradeoffs and improvements

**Result:** Measurable security posture improvement.

---

## Repository Navigation

- `day1-recon.md`
- `day2-enumeration.md`
- `day3-hardening.md`
- `day4-logging.md`
- `day5-runtimedetection.md`
- `day7-detectiontuning.md`
- `screenshots/`
- `evidence/`

---

## Why This Project Matters

This is not a tool demonstration.

It demonstrates:

- Real attacker-to-defender thinking
- Practical Linux hardening
- Runtime configuration validation
- Logging and detection engineering
- Evidence-based documentation
- Professional security communication

---

## Author Note

This lab is intentionally structured to reflect how security work is performed in production environments:

- Changes are validated
- Controls are tested
- Detections are verified
- Improvements are measurable
