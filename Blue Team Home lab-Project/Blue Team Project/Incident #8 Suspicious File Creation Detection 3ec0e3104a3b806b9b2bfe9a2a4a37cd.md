# Incident #8: Suspicious File Creation Detection

Date: Oct. 1, 2026

Role: Security Analyst (Simulation)

Status: 🟢 **Completed**

GitHub Repository: https://github.com/daemons33k/daemons33k

**Case Study:** Detecting a suspicious executable created on the endpoint

We'll create a **harmless test file**, detect its creation with Sysmon, investigate the process responsible, and correlate it in Wazuh.

We will **not download or execute real malware**.

---

## 🎯 What we're investigating

We'll simulate:

> A user/process creates an executable file on the Windows endpoint.
> 

We'll use a harmless copy of an existing Windows executable:

```
C:\Windows\System32\notepad.exe
```

and copy it into a temporary lab directory.

The SOC investigation will answer:

- **Who?** Which user created it?
- **What?** What file was created?
- **When?**
- **Where?**
- **Which process created it?**
- **What was the file hash?**
- **Did Wazuh receive the telemetry?**
- **Is it actually malicious?**

---

# Phase 1 — Create the Lab Directory

Open **PowerShell as Administrator**.

Run:

```
New-Item -Path "C:\SOC-Lab" -ItemType Directory -Force
```

Expected:

```
Directory: C:\
Mode   LastWriteTime   Length Name
----   -------------   ------ ----
d----- ...                    SOC-Lab
```

---

# Phase 2 — Copy a Harmless Windows Executable

Run:

```
Copy-Item "C:\Windows\System32\notepad.exe" "C:\SOC-Lab\SOC-Lab-Test.exe"
```

We are **not executing it**.

We've simply copied a legitimate Windows executable and given it a lab filename.

---

# Phase 3 — Check Sysmon

Open:

**Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**

Now look for:

### Event ID 11

**FileCreate**

Use:

**Filter Current Log... → Event IDs → `11`**

Look for:

```
C:\SOC-Lab\SOC-Lab-Test.exe
```

Open the event.

You should see information such as:

```
Event ID: 11

TargetFilename:
C:\SOC-Lab\SOC-Lab-Test.exe

Image:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

User:
SOC-VICTIM\...
```

The exact fields depend on your Sysmon configuration.

---

# Phase 4 — Get the File Hash

Run:

```
Get-FileHash "C:\SOC-Lab\SOC-Lab-Test.exe" -Algorithm SHA256
```

You'll get something like:

```
Algorithm       Hash
---------       ----
SHA256          ABC123...
```

**Copy the SHA256 hash somewhere.**

This is an important SOC skill because file hashes can be used to identify and correlate files.

468FFE129C395ABF6B21A09EFDF261910A95FB98AA982EAD73CAA7B2B684577E

---

# Phase 5 — Check Wazuh

Go to:

**Wazuh → Explore → Discover**

Search:

```
SOC-Lab-Test.exe
```

If that doesn't work, search:

```
EventID: 11
```

or:

```
C:\SOC-Lab
```

We're looking for the same Sysmon FileCreate event.

---

# Phase 6 — Investigate the Event

Once you've found it, collect:

| Evidence | Value |
| --- | --- |
| Event ID | 11 |
| File | `SOC-Lab-Test.exe` |
| Full path | `C:\SOC-Lab\SOC-Lab-Test.exe` |
| Creating process | Your actual `Image` |
| User | Your actual `User` |
| SHA256 | Your actual hash |
| Timestamp | Actual event time |
| Computer | `SOC-VICTIM` |

### Analyst question

Is this malicious?

**No — in our simulation it is benign.**

We intentionally copied `notepad.exe`.

But the same type of telemetry can be valuable when investigating an unexpected executable appearing in locations such as:

```
Downloads
Temp
AppData
Startup
```

Context is what determines whether the activity warrants escalation.

---

# Phase 7 — Cleanup

After you've confirmed the Sysmon event and Wazuh event, remove the test file:

```
Remove-Item "C:\SOC-Lab\SOC-Lab-Test.exe"
```

Then remove the directory:

```
Remove-Item "C:\SOC-Lab"
```

Verify:

```
Test-Path "C:\SOC-Lab"
```

Expected:

```
False
```

---

# Incident #8 Investigation Flow

```
Copy harmless executable
        ↓
Sysmon Event ID 11
        ↓
File creation detected
        ↓
Collect file path + user + process
        ↓
Calculate SHA256
        ↓
Wazuh → Explore → Discover
        ↓
Correlate event
        ↓
Determine benign/suspicious
        ↓
Clean up
```

## As the SOC Analyst, Your Job Is to Determine

- **Who** created the file?
- **What** file was created?
- **When** was it created?
- **Where** was it created?
- **Which process** created it?
- **What is the SHA256 hash?**
- **Did Wazuh receive the event?**
- **Is the file actually malicious?**
- **What additional evidence would you collect if this were a real alert?**

### Start with these three commands

```
New-Item -Path "C:\SOC-Lab" -ItemType Directory -Force
```

```
Copy-Item "C:\Windows\System32\notepad.exe" "C:\SOC-Lab\SOC-Lab-Test.exe"
```

```
Get-FileHash "C:\SOC-Lab\SOC-Lab-Test.exe" -Algorithm SHA256
```

Then check **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational → Event ID 11**.

Once you see the event, you can proceed directly to Wazuh.