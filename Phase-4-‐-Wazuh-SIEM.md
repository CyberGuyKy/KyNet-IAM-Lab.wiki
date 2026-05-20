# Phase 4 - Wazuh SIEM

## Why Security Monitoring Matters

You can build the most locked-down Active Directory in the world, enforce MFA everywhere, and apply perfect Group Policies and a determined attacker (or a careless insider) can still cause damage. The question is: would you know?

A **SIEM** (Security Information and Event Management) system is what gives you visibility. It collects logs from every machine in your environment, correlates them, and alerts you when something suspicious happens. Without it, security incidents can go undetected for days, weeks, or longer.

I deployed **Wazuh** — an open source SIEM that's used in real enterprise environments and is a legitimate tool to know as a security professional.

## Deploying Wazuh

Wazuh runs on UB01 alongside Keycloak (I gave UB01 extra RAM specifically to handle both). The deployment used Wazuh's automated quickstart installer, which sets up the manager, indexer (OpenSearch), and dashboard all in one go.

## Deploying Agents to Every Windows Machine

<img width="2188" height="422" alt="Wazuh - Install" src="https://github.com/user-attachments/assets/ffaaa9a2-5f3f-4cc7-8c8d-ddd71f84574c" />


<img width="800" height="500" alt="wazuh login" src="https://github.com/user-attachments/assets/bbfa43e6-66ef-488e-86fc-c5c4cf53a961" />

Wazuh works by running a lightweight agent on each machine you want to monitor. The agent collects logs and sends them back to the Wazuh manager on UB01.

I deployed agents to all three Windows machines:

| Machine | IP | Status |
|---------|----|--------|
| DC-01 | 192.168.56.10 | Active |
| MS01 | 192.168.56.20 | Active |
| WS01 | 192.168.56.30 | Active |

<img width="800" height="500" alt="Waz dash dc01 ms01" src="https://github.com/user-attachments/assets/11b6cef8-944a-4414-9bba-f50efc1432e9" />

<img width="800" height="300" alt="wazuh VM dash" src="https://github.com/user-attachments/assets/2376da41-92e8-42e9-bda0-062fcbc03160" />


---

**Having DC-01 monitored is especially important — the Domain Controller is where authentication events live. Any failed logins, account lockouts, or group membership changes happen there first.**

---

<img width="800" height="500" alt="wazuh - dashboard" src="https://github.com/user-attachments/assets/21b36446-2b26-4f4f-b80d-7888743662cc" />

---
----

## Simulating Real Security Events

This is where the lab got genuinely interesting. Rather than just watching Wazuh sit there, I deliberately triggered real security events to see if it would catch them.

### Brute Force / Account Lockout

I simulated a failed login attack by entering the wrong password five times for user `s.mitchell` on WS01. Wazuh captured all five failed login events (Windows Event ID 4625) and then the account lockout event (Event ID 4740) that fired on DC-01.

<img width="800" height="500" alt="wazuh dash 5 alerts pw fail" src="https://github.com/user-attachments/assets/e0afba6d-d558-4bd4-a77f-815aa86d8d91" />

**WAZUH** Dashboard multiple failed logins = lockout

<img width="800" height="500" alt="wazuh - pw fail - lockout" src="https://github.com/user-attachments/assets/95783989-9b54-4dab-b090-2624c22c1cd4" />

---
---

**USER VIEW**


<img width="800" height="500" alt="waz pw fail delay" src="https://github.com/user-attachments/assets/5ee1b901-b145-4a71-88a6-6221d7c9c28a" />



<img width="800" height="500" alt="waz pw fail lockout ss" src="https://github.com/user-attachments/assets/ccfe29c4-b2a6-4ece-8be6-83116f982458" />

This mirrors what happens when an attacker is trying to guess a password or when a legitimate user gets locked out. Either way, your SIEM should be telling you about it.

---
---


### Privilege Escalation Detection

I added a regular user (`s.mitchell`) to the Domain Admins group — one of the most dangerous things that can happen in an AD environment. Wazuh immediately generated a high-severity alert for Event ID 4728 (member added to a privileged group).


<img width="800" height="500" alt="Waz dash priv esc" src="https://github.com/user-attachments/assets/acf8f931-498f-4e1e-8542-2d2f6f8e7fe9" />


In a real environment, this should be a big **RED FLAG**.  This is classic attacker behavior, once they have infiltrated the first step is typically privilege escalation.

I removed the user and confirmed the cleanup event was logged too.

---
---

### File Integrity Monitoring

I configured Wazuh to watch the `C:\KyNetShares` folder on DC01 — the directory containing all the department file shares. Then I created a test file, modified it, and deleted it.

All three events were detected in real time:
- File created — Rule 554 (severity 5)
- File modified — Rule 550 (severity 7)
- File deleted — Rule 553 (severity 7)

**File Adjustments**


<img width="2000" height="300" alt="wazuh - FIM - file move" src="https://github.com/user-attachments/assets/38532c22-d253-4d21-a596-03d7831df1a2" />

**WAZUH ALERT**
<img width="2000" height="300" alt="FIM alerts-KC" src="https://github.com/user-attachments/assets/8480f62d-aa14-4ebe-9346-5be8c61542a0" />


File Integrity Monitoring is a compliance requirement in frameworks like PCI-DSS and HIPAA. If someone views or edits with a sensitive file, you want to know it happened, when it happened, and ideally who did it.


## What This Phase Demonstrated

By the end of Phase 4, the KyNet environment wasn't just functional, it was monitored. Failed logins, privilege changes, and file modifications were all generating real alerts in a real SIEM dashboard. 