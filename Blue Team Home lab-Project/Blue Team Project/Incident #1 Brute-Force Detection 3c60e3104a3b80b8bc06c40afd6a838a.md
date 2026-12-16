# Incident #1: Brute-Force Detection

**Date:** Aug. 23, 2026
**Role:** Security Analyst (Simulation)
**Status:** 🟢 Completed
**GitHub Repository:** https://github.com/daemons33k/daemons33k

## **Lab Architecture & Topology**

This project simulates an enterprise corporate endpoint connected to a centralized **Security Information and Event Management (SIEM)** server.

- **Victim Endpoint:** Windows 11 Pro (`SOC-VICTIM`) running inside Oracle VM VirtualBox.
- **Logging Engine:** Microsoft Sysinternals **Sysmon** tracking advanced process creation (Event ID 1) and process termination (Event ID 5).
- **SIEM Platform:** **Wazuh Server** processing centralized event collection and analytical alert modeling.
- **Network Layout:** Configured via **Bridged Adapters** mapping both systems directly onto a shared testing subnet.

## Incident Case Study: Automated Brute-Force Password Guessing

### **Executive Summary**

On August 23, 2026, a sudden high-velocity spike in authentication events was flagged targeting the local workstation asset `SOC-Victim`. Analytical review of the raw endpoint telemetry and centralized SIEM alert patterns confirmed an automated credential-stuffing attack footprint.

### Technical Investigation Breakdown

#### **Phase A: Endpoint Telemetry Analysis (Windows Event Viewer)**

Try to log in to my own Windows PC with the wrong password using CMD. 

To generate a login error.

`net use \\127.0.0.1\IPC$ /user:.\USERNAME WrongPassword123!`

Error message:

`System error 1326 has occurred.` 

`The user name or passowrd is incorrect.`

Reviewing the ***Event Viewer > Window Logs > Security logs*** revealed an **Event ID 4625 (*An account failed to log on*)**.
• Account For Which Logon Failed**:** `USERNAME`
• **Failure Reason:**  `Unknown user name or bad password.`
• **Source Network Address:** `Localhost loopback connection interface. 127.0.0.1` 

<aside>
💡

Note: 

| CMD Command | Meaning |
| --- | --- |
| `net use` | Try to connect/login |
| `127.0.0.1` | This is the **loopback IP address**. (or It means This computer/This PC)  |
| `IPC$` | Inter-Process Communication (Windows network service) |
| `/user:` | Use the following username. |
| `.\USERNAME` | . = This local computer
The local account named`USERNAME` on this computer. |
| `WrongPassword123!` | Deliberately wrong password |
</aside>

## Using Power shell

## Create Brute force attack

1..150 | % { net use \\localhost AccountPassword123! /u:FakeUser }

Error message:

`System error 1326 has occurred.` 

`The user name or passowrd is incorrect.`150times

Reviewing the ***Event Viewer > Window Logs > Security logs*** revealed an **Event ID 4625 (*An account failed to log on*)**.

- Account For Which Logon Failed**:** `FakeUser`
- **Failure Reason:** `Unknown user name or bad password.`
- **Source Network Address:** `Localhost loopback connection interface. 127.0.0.1`

## **Phase B: SIEM Alert Aggregation (Wazuh Dashboard)**

**The Signature:** Wazuh successfully captured the event ingestion stream.
Rule Trigger: **`Rule id 60122: Logon Failure - Unknown user or bad password`**.
Rule Level: 5

## Key Telemetry Metrics

| **Security Log Parameter** | **Metrics / Analysis Value** |
| --- | --- |
| Monitored Endpoint Asset | `SOC-VICTIM` |
| Event Viewer |  Event ID `4625` |
| Wazuh Detection rule Level | Rule level 5 |
| Environmental Operational State | True Positive (Controlled Test Environment) |

## Operational Lessons Learned & Defensive Actions

Windows event telemetry tracks simple authentication hits, but coupling it with active **Sysmon Event ID 1 & 5** allows an analyst to tie brute-force indicators directly to the exact process path or shell execution layer that spawned the attack.

**Mitigation Blueprint:** To defend real-world endpoints against this specific threat vector, organizations should push localized **Account Lockout Policies** (e.g., freezing user access parameters after 5 failed authentication attempts) alongside enforcing multi-factor verification mechanisms.

Tools: Win-11 VM (Victim), Wazuh SIEM, Wazuh Vm