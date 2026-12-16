# Incident #5: Suspicious Command Execution Detection

Date: Sept. 30, 2026

Role: Security Analyst (Simulation)

Status: 🟢 **Completed**

GitHub Repository: https://github.com/daemons33k/daemons33k

**Case Study:**

Detecting a suspicious command executed through PowerShell

**Goal:**

Generate a harmless command → detect it with Sysmon → investigate the process details → locate it in Wazuh → determine whether it is malicious or benign.

### As the SOC Analyst, Your Job Is to Determine

- **Who?** — Which user launched the process?
- **What?** — What command was executed?
- **When?** — When did it occur?
- **Which computer?** — Which endpoint generated the event?
- **Which process?** — Was it `powershell.exe`, `cmd.exe`, etc.?
- **Parent process?** — What launched PowerShell?
- **Command line?** — What exactly was executed?
- **Is it malicious?** — Or is there a legitimate explanation?
- **What additional evidence should be checked?**
- **What should the SOC analyst do next?**

# Phase 1 — Generate the Activity

On your **SOC-VICTIM Windows 11 VM**:

### 1. Open PowerShell

Go to:

**Start → type `PowerShell` → Windows PowerShell**

Don't use PowerShell as Administrator.

Run this harmless command:

```
powershell.exe -NoProfile -Command "Write-Host 'SOC LAB INCIDENT 5'"
```

The commands don't modify the system.

---

# Phase 2 — Find the Process Creation Event

This is where Sysmon becomes useful.

Open:

**Event Viewer**

Then go to:

**Applications and Services Logs**

→ **Microsoft**

→ **Windows**

→ **Sysmon**

→ **Operational**

Look for:

### Event ID `1`

This means:

> **Process Create**
> 

We're looking for a process involving:

```
powershell.exe
```

### Easier method

On the right side:

**Filter Current Log...**

Set:

```
Event IDs:
1
```

Click **OK**.

---

# Phase 3 — Find PowerShell

Look through the Event ID 1 entries for:

```
Image:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Open the event.

You should see information similar to:

```
Event ID: 1

Image:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

User:
SOC-VICTIM\

CommandLine:
"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" 

ParentImage:
C:\Windows\explorer.exe

ParentCommandLine:
C:\WINDOWS\Explorer.EXE
ParentUser: SOC-VICTIM\Daemon
ProcessId:
{1ad09573-808e-6abc-8d00-000000002300}

ParentProcessId:
5544

Utc Time:
2026-09-30 03:23:44.828
```

**Don't worry if yours looks slightly different.**

---

# Phase 4 — This Is Your Evidence

When you find the PowerShell event, send me these fields:

### 1. Image

Example:

```
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Event ID: 1

Image:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

User:
SOC-VICTIM\

CommandLine:
"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" 

ParentImage:
C:\Windows\explorer.exe

ParentCommandLine:
C:\WINDOWS\Explorer.EXE
ParentUser: SOC-VICTIM\Daemon
ProcessId:
{1ad09573-808e-6abc-8d00-000000002300}

ParentProcessId:
5544

Utc Time:
2026-09-30 03:23:44.828

# Phase 5 — Wazuh

After you've confirmed the event in Event Viewer, open your Wazuh dashboard.

Use your current path:

**Explore → Discover**

Search for:

```
powershell.exe
```

If that gives too many results, try:

```
EventID: 1
```

or search for the specific PowerShell image.

We want to determine whether **the same process creation event reached Wazuh**.

| agent.name | SOC-Victim |
| --- | --- |

| data.win.eventdata.commandLine | \"C:\\WINDOWS\\System32\\WindowsPowerShell\\v1.0\\powershell.exe\" -NoProfile -Command \"Write-Host 'SOC LAB INCIDENT 5'\" |
| --- | --- |
| data.win.eventdata.image | C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe |
| data.win.eventdata.integrityLevel | Medium |
| timestamp | Sep 30, 2026 @ 15:43:34.616 |

| data.win.eventdata.image | C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe |
| --- | --- |