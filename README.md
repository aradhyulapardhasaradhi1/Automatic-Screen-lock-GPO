# Automatic-Screen-lock-GPO
# Group Policy Lab: Automatic Screen Lock (Machine Inactivity Limit)

This lab configures a Group Policy Object (GPO) in an Active Directory domain so that domain-joined Windows 11 computers lock automatically after a period of inactivity. It is part of my [Active Directory Home Lab](README.md) on VMware Workstation Pro.

---

## Table of Contents

1. [Overview](#overview)
2. [Environment](#environment)
3. [Policy Configuration](#policy-configuration)
4. [Implementation Steps](#implementation-steps)
5. [Testing and Verification](#testing-and-verification)

---

## Overview

| Item | Details |
|------|---------|
| Goal | Automatically lock domain computers after inactivity |
| GPO name | `automatic screen lock` |
| Domain | `Pardhu.com` |
| Domain Controller | `DC01.Pardhu.com` (Windows Server 2025) |
| Linked to | `DC01-Practice > Computers` OU |
| Target | Windows 11 Enterprise client joined to the domain |
| Policy setting | Interactive logon: Machine inactivity limit |
| Value used | 30 seconds (for testing) |

**Why it matters:** An unattended, unlocked computer is a security risk. Locking the screen after a period of inactivity is a standard security control, and a GPO lets an administrator enforce it on every computer at once instead of configuring each one by hand.

---

## Environment

| VM | Operating System | Role |
|----|------------------|------|
| DC01 | Windows Server 2025 | Domain Controller, Group Policy Management |
| Client | Windows 11 Enterprise | Domain-joined computer that receives the policy |

---

## Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options |
| Policy name | **Interactive logon: Machine inactivity limit** |
| Value | **30 seconds** |
| Scope | Computers in the `DC01-Practice/Computers` OU |

This is a **computer-side** setting, so the GPO has to be linked to an OU that contains the **computer accounts**, not the user accounts. That is why it is linked to the `Computers` OU.

---

## Implementation Steps

### 1. Create the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Expanded **Forest: Pardhu.com > Domains > Pardhu.com > DC01-Practice**.
- Right-clicked the **Computers** OU and chose **Create a GPO in this domain, and Link it here...**
- Named the GPO `automatic screen lock`.

### 2. Edit the GPO
- Right-clicked `automatic screen lock` and chose **Edit**.
- Went to **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options**.
- Opened **Interactive logon: Machine inactivity limit**.
- Ticked **Define this policy setting** and set it to **30 seconds**.
- Clicked **Apply** and **OK**.

### 3. Apply the policy on the client
On the Windows 11 client, from an elevated Command Prompt:

```cmd
gpupdate /force
```

Then restarted the computer, because some computer-side settings are applied at startup.

---

## Testing and Verification

### Functional test
1. Signed in to the Windows 11 client with a domain account.
2. Ran `gpupdate /force` and restarted.
3. Signed in again and left the computer idle (no mouse or keyboard input).
4. After **30 seconds**, the screen locked automatically and the sign-in screen appeared.



## Author

**Pardha Saradhi Aradhyula**
[LinkedIn](https://www.linkedin.com/in/pardhasaradhiaradhyula) | [GitHub](https://github.com/aradhyulapardhasaradhi1)
