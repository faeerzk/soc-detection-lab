# Incident #2: Suspicious Encoded PowerShell Execution

**Date:** Aug. 28, 2026
**Role:** Security Analyst (Simulation)
**Status:** 🟢 Completed
**GitHub Repository:** https://github.com/daemons33k/daemons33k

### Scenario

This happened on a company computer:

> An employee's Windows machine generated a suspicious PowerShell execution event.
> 

Power Shell command:

```jsx
powershell.exe -Command "Invoke-Expression 'whoami; ipconfig'"
```

As the SOC analyst, your job is to determine:

- Who ran it?
- What command was executed?
- When did it happen?
- Which computer?
- Is the command actually malicious?

Windows Event Viewer

![image.png](Incident%20#2%20Suspicious%20Encoded%20PowerShell%20Executio/image.png)

Wazuh Dashboard

![image.png](Incident%20#2%20Suspicious%20Encoded%20PowerShell%20Executio/image%201.png)

![image.png](Incident%20#2%20Suspicious%20Encoded%20PowerShell%20Executio/c967e94b-ee67-46c1-8abd-d7e5a3fe0897.png)

- Who ran it? 
User: SOC-VICTIM\USER
- What command was executed?  
Command "Invoke-Expression 'whoami; ipconfig'”
- When did it happen? 
28/8/2026 3:49:45 pm
- Which computer?  
SOC-VICTIM
- Is the command actually malicious? 
SIEM Wazuh
Rule Level: level 4 
Integrity Level: High

Endpoint Telemetry Event Viewer: 
Event ID: Event ID 1
Integrity Level: High

The command is not malicious on its own. However, given the context that this execution possessed full Admin privileges, it mimics critical post exploitation reconnaissance behavior. This can be flagged as an IOC (indicator of compromise).