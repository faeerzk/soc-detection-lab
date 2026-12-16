# Incident #4: Suspicious Network Connection Detection

Date: Sept. 12, 2026

Role: Security Analyst (Simulation)

Status: 🟡 In Progress

GitHub Repository: https://github.com/daemons33k/daemons33k

## Lab Architecture & Topology

This project simulates an enterprise Windows endpoint monitored by a centralized **Security Information and Event Management (SIEM)** platform.

- **Victim Endpoint:** Windows 11 Pro (`SOC-VICTIM`) running inside VM VirtualBox.
- **Logging Engine:** Microsoft Sysinternals **Sysmon** monitoring process creation and network connection activity.
- **SIEM Platform:** **Wazuh Server** collecting, analyzing, and correlating endpoint telemetry.
- **Endpoint Protection:** Microsoft Defender Antivirus.
- **Network Analysis:** Windows networking tools and Wireshark may be used for supporting investigation.
- **Network Layout:** Configured via **Bridged Adapter** on the isolated testing environment.

---

# Incident Case Study: Suspicious Outbound Network Connection

### Executive Summary

A simulated suspicious outbound network connection was generated from the `SOC-VICTIM` Windows endpoint.

The objective is to determine whether the connection represents legitimate application activity or potentially suspicious communication requiring further investigation.

---

# As the SOC Analyst, Your Job Is to Determine:

- **Which computer** initiated the connection?
- **Which process** initiated the connection?
- **Which user** was responsible?
- **What destination IP/domain** was contacted?
- **What destination port** was used?
- **When** did the connection occur?
- **What protocol** was involved?
- **Was the destination legitimate?**
- **Is the connection potentially malicious?**
- **What additional evidence should be investigated?**
- **What defensive action should be taken?**

# 🔰 PART 1 — Generate the Network Event

We're going to make this **very simple**.

We're going to use Windows PowerShell to make a normal HTTP connection to a safe website.

### Step 1 — Open PowerShell

Inside your `SOC-VICTIM` VM:

**Start → type `PowerShell` → click Windows PowerShell**

---

### Step 2 — Run this command

Copy/paste:

```
Test-NetConnection example.com -Port 80
```

Press **Enter**.

This simply asks Windows:

> "Can I establish a TCP connection to example.com on port 80?"
> 

It doesn't exploit anything.

---

## Step 3 — Look at the result

You should see something similar to:

```
ComputerName     : example.com
RemoteAddress    : xxx.xxx.xxx.xxx
RemotePort       : 80
InterfaceAlias   : Ethernet
TcpTestSucceeded : True
```

Your IP address may be different.

### Don't worry if `TcpTestSucceeded` says `False`.

We're primarily interested in generating the network activity.

| Field | Value |
| --- | --- |
| Computer | `example.com` |
| Destination IP | `172.66.147.243` |
| Destination Port | `80` |
| Interface | `Ethernet` |
| TCP connection | `True` |

## Step 4 — Find Sysmon Event ID 3

Inside your **SOC-VICTIM Windows VM**:

### 1. Open Event Viewer

Press:

**Windows key → type `Event Viewer` → open it**

Then navigate exactly:

**Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**

Click **Operational**.

<aside>
💡

I did not manage to find any Event ID 3 on Event Viewer

</aside>

> **Dianogstic**
Run powershell as admin `C:\Windows\Sysmon64.exe -c`
> 

Current configuration:

Service name: `Sysmon64`

Driver name: `SysmonDrv`

Config file: `C:\Users\USERNAME\Downloads\Sysmon\Sysmon64.exe -i`

Hashing Algorithms: `SHA256`

Network connection: `disabled`

Archive Directory: -

Image loading: `disabled`

CRL checking: `enabled`

DNS lookup: `enabled`

No rules installed

Detected that my network connection is `disabled`, this is why im unable to see `Event id 3`.

Lets enable the Network Connection.

### **The Fix: Apply the XML Configuration**

1. Open **Notepad**.
2. Paste this exact configuration into the window. This explicitly enables the network extension and sets an empty exclusion rule, which forces Sysmon to capture *everything*:
    
    ```
    <Sysmonschemaversion="4.90">
      <EventFiltering>
        <NetworkConnectonmatch="exclude" />
      </EventFiltering>
    </Sysmon>
    ```
    
3. Save the file directly inside your `C:\Windows\` directory (or your Downloads folder) and name it exactly **`sysmon_config.xml`**.

`C:\Windows\Sysmon64.exe -c` + File path to where sysmon_config.xml is, for my case its inside Downloads folder

`C:\Windows\Sysmon64.exe -c C:\Users\USERNAME\Downloads\Sysmon` 

Check if the Network connection is enabled by running this command:

`C:\Windows\Sysmon64.exe -c`

The Network connection should be Enabled now.

Now lets go back to Step 3 and run
`Test-NetConnection [example.com](http://example.com) -Port 80`

### Step 5 — Examine the Event ID 3

Go to:

**Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**

Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
User: SOC-VICTIM\USER
Protocol: tcp
SourceIp: 192.168.0.41
SourcePort: 63291
DestinationHostname:  SOC-VICTIM
DestinationIp: 172.66.147.243
DestinationPort: 80
Initiated:  true
UtcTime: 2026-09-13 14:11:03.541

> I generated a controlled outbound TCP connection from PowerShell to `example.com` on port 80. Sysmon Event ID 3 recorded the network connection, including the originating process, user, source IP and port, destination IP and port, and timestamp.
> 

# Step 6 — Find the same event in Wazuh

Now let's see whether your SIEM received it.

Open your **Wazuh Dashboard**.

Go to:

**Threat Hunting → Events**

Then select your Windows agent:

**`SOC-Victim (001)`**

In the search box, search for:

```
172.66.147.243
```

Give it a few seconds.

### If you see an event

Click/open the event.

We're looking for the same information:

- Event ID = `3`
- `powershell.exe`
- Destination IP = `172.66.147.243`
- Destination port = `80`
- Protocol = TCP
- Source IP
- User
- Timestamp