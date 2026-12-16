# Incident #7: Windows Service Creation Detection

Date: Oct. 1, 2026

Role: Security Analyst (Simulation)

Status: 🟢 **Completed**

GitHub Repository: https://github.com/daemons33k/daemons33k

**Case Study:** Detecting the creation of a new Windows service.

This is a useful SOC scenario because attackers can abuse services for persistence, but **we'll only create a harmless temporary service in your lab**.

### What we'll investigate

- **Who** created the service?
- **What** service was created?
- **When?**
- **Which computer?**
- **What executable does it point to?**
- **Did Wazuh receive the event?**
- **Is the activity legitimate or suspicious?**

### Main Windows Event

We'll focus on:

**Event ID 7045 — A new service was installed in the system.**

---

## Phase 1 — Create the harmless test service

On `SOC-VICTIM`, open:

**PowerShell → Run as administrator**

Run:

```
sc.exe create SOC-Lab-Service binPath= "C:\Windows\System32\cmd.exe /c exit" start= demand
```

You should get:

```
[SC] CreateService SUCCESS
```

This creates a service called:

```
SOC-Lab-Service
```

It is configured for **manual start**, so it won't automatically run when Windows boots.

**Do not start the service.**

---

## Phase 2 — Find Event ID 7045

Open:

**Event Viewer**

Go to:

**Windows Logs → System**

On the right:

**Filter Current Log...**

Enter:

```
7045
```

Click **OK**.

You should find an event similar to:

```
A service was installed in the system.
```

Open it.

---

## Phase 3 — Collect the evidence

Look for:

```
Service Name:
SOC-Lab-Service
```

and:

```
Service File Name:
C:\Windows\System32\cmd.exe /c exit
```

Also record:

```
Service Name:  SOC-Lab-Service
Service File Name:  C:\Windows\System32\cmd.exe /c exit
Service Type:  user mode service
Service Start Type:  demand start
Service Account:  LocalSystem
```

- Account Name LocalSystem
- Service Type user mode service
- Start Type demand start
- Event timestamp 1/10/2026 7:20:09 am
- Computer name SOC-VICTIM

These are the pieces a SOC analyst would use to determine whether the service is expected.

---

## Phase 4 — Check Wazuh

Go to:

**Wazuh → Explore → Discover**

Search:

```
7045
```

If that doesn't find it, search:

```
SOC-Lab-Service
```

We're checking whether the Windows System event was forwarded to Wazuh.

---

## Phase 5 — Remove the test service

**Only after you've confirmed the event in Wazuh**, remove the test service.

Run Administrator PowerShell:

```
sc.exe delete SOC-Lab-Service
```

Expected:

```
[SC] DeleteService SUCCESS
```

---

### Our investigation flow

```
Create temporary service
        ↓
Windows Event ID 7045
        ↓
Investigate service details
        ↓
Wazuh → Explore → Discover
        ↓
Determine legitimate / suspicious
        ↓
Remove test service
        ↓
Document Incident #7
```

# Phase 6 — Investigate Like a SOC Analyst

Now ask the standard questions.

## As the SOC Analyst, Your Job Is to Determine

### Who?

Who created/installed the service?

Check the available Windows event information.

### What?

A new Windows service called:

```
SOC-Lab-Service
```

was installed.

### When?

Use the timestamp from Event ID 7045.

### Which computer?

```
SOC-VICTIM
```

### What executable?

The service was configured with:

```
C:\Windows\System32\cmd.exe /c exit
```

### Does it automatically start?

No.

We specified:

```
start= demand
```

So the service is manually started rather than automatically starting with Windows.

### Is it malicious?

**For this simulation, no.**

We deliberately created the service ourselves.

That distinction is important:

> **Event 7045 is suspicious-worthy telemetry, not proof of malware.**
> 

In a real SOC investigation, an unexpected service would require additional investigation.

---

# Phase 7 — Remove the Service

Once you've confirmed the Event 7045 in Wazuh, return to **Administrator PowerShell**.

Run:

```
sc.exe delete SOC-Lab-Service
```

Expected:

```
[SC] DeleteService SUCCESS
```

Then verify:

```
sc.exe query SOC-Lab-Service
```

You should get something indicating that the service does not exist, such as:

```
[SC] OpenService FAILED
```

That's expected.

---

# Phase 8 — Optional Cleanup Check

You can also check the service list:

```

```

Ideally, `SOC-Lab-Service` should no longer appear.