# Purple Team Lab – Day 5: Runtime Detection & Alert Validation

## Objective
Validate runtime threat detection by generating a controlled security-relevant event and confirming Falco successfully detects and records the activity.

---

## Detection Validation – Sensitive File Access

**Action:**  
Executed a privileged read of `/etc/shadow` to simulate sensitive credential file access on the target system.

**Command Used:**  
`sudo cat /etc/shadow`

**Purpose:**  
Trigger a high-signal runtime security event to confirm Falco is actively monitoring system behavior and capable of detecting risky access to sensitive files.

**Status:**  
Detection successful. Falco generated warnings indicating a sensitive file was opened for reading by a non-trusted program (parent process: `sudo`).

### Screenshot
![Falco Shadow Access Detection](screenshots/falco-shadow-access-day5.png)

---

## Detection Source Validation – Falco Journal + Service Check

**Action:**  
Verified Falco is running and confirmed the detection is recorded in the system journal.

**Command Used:**  
`sudo systemctl status falco --no-pager`  
`sudo journalctl -u falco-modern-bpf --since "10 minutes ago" --no-pager | tail -50`

**Purpose:**  
Confirm the Falco service is active and that detections are being logged reliably for review and investigation workflows.

**Status:**  
Falco service active and running. Runtime detection entries present in the journal.

---

## Outcome
Falco runtime detection is operational and produces investigation-ready telemetry for sensitive file access events.
