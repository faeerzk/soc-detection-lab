# When to check Windows Security Logs When to check Sysmon Logs

**GitHub Repository:** https://github.com/daemons33k/daemons33k

## Check Windows Security Logs for "Who and What" (Access & Auth)

```jsx
Microsoft -> Windows Log -> Security
```

The Windows Security log is the native operating system auditor. You check it during an investigation to determine how an entity authenticated or what permissions were changed. 

- **Authentication & Logon Tracking:** Pinpointing successful or failed user logons, explicit credential usage, and remote connections via RDP or SMB (e.g., Event IDs **4624**, **4625**).
- **Account & Group Governance:** Investigating when users are created, deleted, or added to high-privileged groups like Domain Admins.
- **Object Access & Rights:** Tracking who opened, modified, or deleted a specific sensitive file or folder, or when a registry key's ACL permission was altered.
- **Clearing Evidence:** Confirming if a threat actor deliberately wiped the audit trail, which generates Event ID **1102**.

---

## Check Sysmon Logs for "How and Why" (Behavioral Execution)

```jsx
Application and Services Logs -> Microsoft-> Windows-> Sysmon -> Operational 
```

**Sysmon (System Monitor)** fills the major gaps of native logging. It provides continuous tracking of host activity, tracking execution lineages and network behaviors rather than simple access boundaries.

- **Process Lineage & Context:** Identifying exactly *how* a process was launched. While Security Log Event 4688 logs process creation, Sysmon Event ID **1** captures the complete **command-line arguments, parent-child process tree, and file hashes** (MD5/SHA256).
- **Network & DNS Activity:** Finding which process initiated a network connection or initiated a lookup for a specific malicious domain (Event IDs **3** and **22**).
- **File System Integrity:** Catching when a file is surreptitiously created in a `Temp` or `Public` directory (Event ID **11**), or when a process manipulates a file creation time to hide its tracks ("timestomping", Event ID **2**).
- **Advanced Exploit Methods:** Tracking low-level attacker behavior like code injections (Event ID **8**: `CreateRemoteThread`), driver loading (**6**), or unauthorized WMI consumer creation (**19–21**).