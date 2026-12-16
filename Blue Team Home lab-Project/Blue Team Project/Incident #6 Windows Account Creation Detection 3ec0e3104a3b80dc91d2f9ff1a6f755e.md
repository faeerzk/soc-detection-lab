# Incident #6: Windows Account Creation Detection

Date: Oct. 1, 2026

Role: Security Analyst (Simulation)

Status: 🟢 **Completed**

GitHub Repository: https://github.com/daemons33k/daemons33k

**Case Study:** Detecting the creation of a new local Windows user account.

This is a useful SOC scenario because unexpected account creation can be an important security event. We'll simulate it **safely on your isolated `SOC-VICTIM` VM**, then investigate the Windows Security log and Wazuh.

We will **create a temporary lab account and remove it afterward**.

---

## 🎯 What we're trying to detect

We'll create a test account:

```
soc-testuser
```

Then investigate:

**Who created it?**

**What account was created?**

**When?**

**On which computer?**

**Was it enabled?**

**Did Wazuh receive the event?**

**Is it malicious or legitimate?**

---

# Phase 1 — Create the Test Account

On `SOC-VICTIM`, open:

**PowerShell → Run as administrator**

Run:

```
net user soc-testuser "SOCLabTemp" /add
```

You should receive:

```
The command completed successfully.
```

⚠️ This account exists only for our lab.

**Don't add it to Administrators.** We deliberately want a normal user account.

---

# Phase 2 — Find the Security Event

Open:

**Event Viewer**

Go to:

**Windows Logs → Security**

On the right:

**Filter Current Log...**

For **Event IDs**, enter:

```
4720
```

Click **OK**.

### Event ID 4720

This means:

> **A user account was created.**
> 

You should find an event showing the newly created account.

Open it.

---

# Phase 3 — Collect the Evidence

In the Event 4720, look for these fields:

### New Account

Look for:

```
New Account Name:
soc-testuser
```

### Account Domain

Something similar to:

```
SOC-VICTIM
```

### Subject

This tells us **who performed the account creation**.

Look for:

```
Subject Account/User Name: Daemon
```

and:

```
Subject Domain Name: SOC-VICTIM
```

### Time

Look for:

```
Logged: 1/10/2026 5:35:23 am
```

or the event timestamp.

---

# Phase 4 — Check Wazuh

Now open your Wazuh dashboard.

Use your current path:

**Explore → Discover**

Search:

```
4720/4722
```

If necessary, search:

```
soc-testuser
```

We want to find the same account-creation event in Wazuh.

```
data.win.system.message             "A user account was enabled.
```

```
Subject:
Account Name:		Daemon
Account Domain:		SOC-VICTIM

Target Account:
Account Name:		soc-testuser
```

---

# Phase 5 — Remove the Test Account

**Only after you've confirmed the event in Wazuh**, remove the temporary account.

Open Administrator PowerShell:

```
net user soc-testuser /delete
```

You should see:

```
The command completed successfully.
```

This will generate another Windows account-management event, which is actually useful evidence too.

Event viewer

```
ID: 4726
```

Wazuh

```
data.win.system.message
"A user account was deleted.
```

```
Subject:
Account Name:		Daemon
Account Domain:		SOC-VICTIM

Target Account:
Account Name:		soc-testuser
```

---

## 🧠 What we'll learn

This incident introduces a different type of SOC telemetry:

```
Windows Security Event
        ↓
Event ID 4720
        ↓
New local account detected
        ↓
Wazuh
        ↓
SOC investigation
        ↓
Determine legitimate vs suspicious
```

And there's an important real-world SOC concept here:

> **An account creation event is not automatically malicious.**
> 

An administrator creating an account for a legitimate employee is normal. An unexpected account created outside normal administrative procedures could warrant investigation.