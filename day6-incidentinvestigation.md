# Purple Team Lab – Day 6: Incident Investigation & Analyst Triage

## Objective
Simulate a Blue Team incident response workflow by investigating a Falco runtime alert generated from sensitive file access. Correlate detection data with system context to demonstrate analyst-level triage, validation, and documentation.

---

## Incident Overview

A Falco runtime alert was generated indicating that a sensitive system file was accessed by a non-trusted process. The alert was triggered when `/etc/shadow` was read using a privileged command execution.

This activity is treated as a **potential credential access event** and investigated from a defender perspective.

---

## Detection Source

**Tool:** Falco (modern eBPF engine)  
**Rule Triggered:** Sensitive file opened for reading by non-trusted program  
**Severity:** Warning  
**Affected Host:** linux-prod-01  

---

## Alert Validation

**Action:**  
Reviewed Falco service status and confirmed active runtime detection.

**Command Used:**  
sudo systemctl status falco --no-pager

**Status:**  
Falco service confirmed active and running under the modern eBPF engine.

---

## Event Investigation

**Action:**  
Queried Falco logs directly from journald to identify the triggering process, user context, and accessed file.

**Command Used:**  
sudo journalctl -u falco-modern-bpf --since "15 minutes ago" --no-pager

**Findings:**  
Falco reported multiple warnings indicating access to `/etc/shadow`.  
The triggering process was identified as `/usr/bin/cat`.  
The parent process was `sudo`.  
The executing user was `analyst`.

---

## Root Cause Analysis

**Determination:**  
The alert was generated intentionally as part of controlled lab activity when the analyst user executed:

sudo cat /etc/shadow

This behavior is expected in an administrative context but correctly detected by Falco due to the sensitive nature of the file.

---

## Analyst Assessment

**Conclusion:**  
This event represents a **true positive detection** with **benign intent**.  
No evidence of malicious persistence, lateral movement, or exploitation was identified.

---

## Response Decision

**Action Taken:**  
No containment or remediation required.

**Justification:**  
- Activity originated from an authorized administrative user  
- Command execution aligned with lab validation objectives  
- No abnormal follow-on behavior detected  

---

## Detection Value

This alert demonstrates:
- Effective runtime visibility into sensitive file access
- Accurate attribution of user, process, and parent process
- Practical signal quality suitable for SOC triage workflows

---

## Screenshot

![Falco Shadow Access Alert](screenshots/falco-shadow-access-day5.png)

---

## Lessons Learned

- Falco provides high-fidelity detection for credential-access techniques
- Runtime alerts require contextual triage to differentiate benign admin activity from malicious behavior
- Combining detection tooling with analyst reasoning is critical to avoid false positives

---

## Day 6 Status

Incident successfully investigated, validated, and documented using a Blue Team–oriented workflow.
