# Purple Team Lab – Day 1: Reconnaissance

## Objective
Perform basic SSH reconnaissance on the target Linux server from an attacker perspective to establish baseline exposure and network visibility.

## Lab Architecture (Baseline)

The lab environment was reviewed to establish a baseline before enumeration and hardening activities.

### Screenshot
![Lab Architecture](screenshots/ping-day1.png)

## Reconnaissance Activity – Network & SSH Enumeration

**Action:**  
Performed network discovery, reachability testing, and SSH service enumeration against the target Linux server from Kali Linux.

**Purpose:**  
Identify externally exposed services, confirm SSH availability, and document the initial attack surface prior to hardening and Blue Team improvements.

**Commands Executed:**  
- `ip a`  
- `ping 192.168.56.10`  
- `nmap -sV -p 22 192.168.56.10`  
- `sudo hostnamectl set-hostname linux-prod-01`  
- `sudo systemctl status ssh`  
- `sudo ip a`

**Status:**  
Reconnaissance completed successfully.  
- Target host reachable with 0% packet loss  
- SSH service active and listening on `0.0.0.0:22`  
- Port `22/tcp` open  
- Running **OpenSSH 9.6p1 on Ubuntu 24.04**  
- Default user identified: `analyst`  

**Environment Details:**  
- Hypervisor: VirtualBox  
- Network: Internal (`lab-net`)  
- `linux-prod-01` (Ubuntu Server): `192.168.56.10`  
- `kali-attacker-01` (Kali Linux): `192.168.56.11`  

### Screenshots
![Nmap Recon](screenshots/nmap-day1.png)  
![Network Connectivity](screenshots/ping-day1.png)  
![SSH Service Status](screenshots/ssh-status-day1.png)

