# Windows Fundamentals Part 2 — TryHackMe  
Room: https://tryhackme.com/room/windowsfundamentals2  

---

## 1. Introduction

This module focuses on Windows utilities used for troubleshooting and system configuration.  
To follow along, the room provides a virtual machine accessible via browser or RDP.

---

## 2. System Configuration (MSConfig)

MSConfig is used for advanced troubleshooting, especially startup issues.

Open via:

```
Win + R → msconfig
```

MSConfig Tabs:

- **General** — Normal, Diagnostic, Selective startup  
- **Boot** — Boot options  
- **Services** — Background services  
- **Startup** — Startup items (redirects to Task Manager in Win10/11)  
- **Tools** — Launch diagnostic utilities  

### Q1: What service lists Systems Internals as the manufacturer?  
<details>
<summary>Answer</summary>

PsShutdown

</details>
### Q2: Whom is the Windows license registered to?  
<details>
<summary>Answer</summary>

Windows User

</details>
### Q3: What is the command for Windows Troubleshooting?  
<details>
<summary>Answer</summary>

`C:\Windows\System32\control.exe /name Microsoft.Troubleshooting`

</details>
### Q4: What command opens the Control Panel?  
<details>
<summary>Answer</summary>

`control.exe`

</details>
---

## 3. Change UAC Settings

User Account Control (UAC) prevents unauthorized system changes.  
The UAC Settings tool adjusts notification levels.

### Q1: What is the command to open UAC Settings?  
<details>
<summary>Answer</summary>

`UserAccountControlSettings.exe`

</details>
---

## 4. Computer Management (compmgmt.msc)

Computer Management consolidates administrative tools:

### System Tools
- Task Scheduler  
- Event Viewer  
- Shared Folders  

### Storage
- Disk Management  

### Services and Applications
- Services  
- WMI Control  

### Q5: What is the command to open Computer Management?  
<details>
<summary>Answer</summary>

`compmgmt.msc`

</details>
### Q6: At what time does GoogleUpdateTaskMachineUA run daily?  
<details>
<summary>Answer</summary>

6:15 AM

</details>
### Q7: What is the name of the hidden shared folder?  
<details>
<summary>Answer</summary>

sh4r3dF0Ld3r

</details>
---

## 5. System Information (msinfo32)

System Information provides detailed hardware and software data.

Sections:

- System Summary  
- Hardware Resources  
- Components  
- Software Environment  

Environment Variables store OS paths such as `%windir%` and `%SystemRoot%`.

### Q8: What is the command to open System Information?  
<details>
<summary>Answer</summary>

`msinfo32.exe`

</details>
### Q9: What is listed under System Name?  
<details>
<summary>Answer</summary>

THM-WINFUN2

</details>
### Q10: What is the value for ComSpec?  
<details>
<summary>Answer</summary>

`%SystemRoot%\system32\cmd.exe`

</details>
---

## 6. Resource Monitor (resmon)

Resource Monitor provides real‑time monitoring of:

- CPU usage  
- Memory allocation  
- Disk activity  
- Network connections  

### Q11: What is the command to open Resource Monitor?  
<details>
<summary>Answer</summary>

`resmon.exe`

</details>
---

## 7. Command Prompt (cmd.exe)

Command Prompt is essential for Windows administration and cybersecurity.

Useful commands:

```
hostname
whoami
ipconfig
netstat
net help
```

### Q12: What is the full command for Internet Protocol Configuration in MSConfig Tools?  
<details>
<summary>Answer</summary>

`C:\Windows\System32\cmd.exe /k %windir%\system32\ipconfig.exe`

</details>
### Q13: How do you show detailed IP configuration?  
<details>
<summary>Answer</summary>

`ipconfig /all`

</details>
---

## 8. Registry Editor

The Windows Registry stores system and application configuration.

Root keys include:

- HKEY_CURRENT_USER  
- HKEY_LOCAL_MACHINE  

Editing the registry incorrectly can cause system instability.

### Q14: What is the command to open the Registry Editor?  
<details>
<summary>Answer</summary>

`regedt32.exe`

</details>
---

## Summary

Windows Fundamentals Part 2 introduces key administrative tools:

- MSConfig  
- Computer Management  
- System Information  
- Resource Monitor  
- Command Prompt  
- Registry Editor  
