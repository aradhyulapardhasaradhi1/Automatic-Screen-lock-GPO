# Group Policy Object (GPO) Labs

This repository collects my Group Policy labs in an Active Directory domain. Each lab uses a Group Policy Object (GPO) to enforce one setting on domain-joined Windows 11 computers. All labs are part of my [Active Directory Home Lab](README.md) on VMware Workstation Pro.

| # | Lab | GPO name | Scope | Setting type |
|---|-----|----------|-------|--------------|
| 1 | [Enforcing a Company Desktop Wallpaper](#lab-1-enforcing-a-company-desktop-wallpaper) | `wallpaper` | `DC01-Practice > Users` OU | User-side |
| 2 | [Automatic Screen Lock (Machine Inactivity Limit)](#lab-2-automatic-screen-lock-machine-inactivity-limit) | `automatic screen lock` | `DC01-Practice > Computers` OU | Computer-side |

---

## Table of Contents

1. [Lab Environment](#lab-environment)
2. [Lab 1: Enforcing a Company Desktop Wallpaper](#lab-1-enforcing-a-company-desktop-wallpaper)
3. [Lab 2: Automatic Screen Lock (Machine Inactivity Limit)](#lab-2-automatic-screen-lock-machine-inactivity-limit)
4. [User-Side vs. Computer-Side Policy](#user-side-vs-computer-side-policy)
5. [Skills Demonstrated](#skills-demonstrated)
6. [Author](#author)

---

## Lab Environment

Both labs use the same two virtual machines.

| Item | Details |
|------|---------|
| Domain | `Pardhu.com` |
| Domain Controller | `DC01.Pardhu.com` (Windows Server 2025): domain controller, file share (`NETLOGON`), Group Policy Management |
| Client | Windows 11 Enterprise, joined to the domain: receives the policies |
| Hypervisor | VMware Workstation Pro |
| OU structure | `DC01-Practice` with child OUs `Computers`, `Groups`, `Users` |

---

## Lab 1: Enforcing a Company Desktop Wallpaper

### Overview

This lab uses a GPO to set the same desktop wallpaper for domain users on a Windows 11 client. The wallpaper image is stored on the Domain Controller's `NETLOGON` share so every domain computer can reach it.

| Item | Details |
|------|---------|
| Goal | Apply one standard wallpaper to domain users |
| GPO name | `wallpaper` |
| Linked to | `DC01-Practice > Users` OU |
| Policy setting | Desktop Wallpaper (User Configuration) |
| Wallpaper file | `\\DC01\netlogon\Bold Blue Pardhu.com on White.png` |
| Wallpaper style | Fill |

**Why it matters:** Companies use a standard wallpaper for branding, notices or consistency. A GPO applies it to every user in an OU at once and stops users from changing it, so no one has to configure each computer by hand.

### Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | User Configuration > Policies > Administrative Templates > Desktop > Desktop |
| Policy name | **Desktop Wallpaper** |
| State | **Enabled** |
| Wallpaper Name | `\\DC01\netlogon\Bold Blue Pardhu.com on White.png` |
| Wallpaper Style | **Fill** |
| Scope | Users in the `DC01-Practice/Users` OU |

This is a **user-side** setting, so the GPO is linked to the OU that contains the **user accounts**. It applies when a user in that OU signs in to a domain computer.

> **Note:** A UNC path (`\\server\share\file`) is used instead of a local path so the image is reachable from any domain computer. The `NETLOGON` share is readable by all authenticated domain users by default.

### Implementation Steps

#### 1. Place the wallpaper on the NETLOGON share
- On DC01, opened File Explorer and browsed to `\\DC01\netlogon`.
- Copied the image `Bold Blue Pardhu.com on White.png` (PNG, about 1 MB) into the share.

Local folder behind the share on the DC:

```
C:\Windows\SYSVOL\sysvol\Pardhu.com\scripts
```

#### 2. Create the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Expanded **Forest: Pardhu.com > Domains > Pardhu.com > DC01-Practice**.
- Right-clicked the **Users** OU and chose **Create a GPO in this domain, and Link it here...**
- Named the GPO `wallpaper`.

#### 3. Configure the wallpaper setting
- Right-clicked the `wallpaper` GPO and chose **Edit**.
- Went to **User Configuration > Policies > Administrative Templates > Desktop > Desktop**.
- Opened **Desktop Wallpaper** and selected **Enabled**.
- Entered the wallpaper path: `\\DC01\netlogon\Bold Blue Pardhu.com on White.png`
- Set **Wallpaper Style** to **Fill**.
- Clicked **Apply** and **OK**.

#### 4. Apply the policy on the client
On the Windows 11 client, from Command Prompt:

```cmd
gpupdate /force
```

Then restarted the computer and signed in with a domain user.

### Testing and Verification

1. Signed in to the Windows 11 client with a domain user from the `Users` OU.
2. Ran `gpupdate /force` and restarted.
3. After signing in, the desktop showed the **pardhu.com** wallpaper from the GPO.

### Result

The Windows 11 client displayed the company wallpaper after policy refresh and sign-in, which confirms that:
- the GPO is linked to the correct OU,
- the signed-in user is inside that OU,
- the client can reach the image on the `NETLOGON` share,
- the **Desktop Wallpaper** setting works as configured.

---

## Lab 2: Automatic Screen Lock (Machine Inactivity Limit)

### Overview

This lab configures a GPO so that domain-joined Windows 11 computers lock automatically after a period of inactivity.

| Item | Details |
|------|---------|
| Goal | Automatically lock domain computers after inactivity |
| GPO name | `automatic screen lock` |
| Linked to | `DC01-Practice > Computers` OU |
| Policy setting | Interactive logon: Machine inactivity limit |
| Value used | 30 seconds (for testing) |

**Why it matters:** An unattended, unlocked computer is a security risk. Locking the screen after a period of inactivity is a standard security control, and a GPO lets an administrator enforce it on every computer at once instead of configuring each one by hand.

### Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options |
| Policy name | **Interactive logon: Machine inactivity limit** |
| Value | **30 seconds** |
| Scope | Computers in the `DC01-Practice/Computers` OU |

This is a **computer-side** setting, so the GPO has to be linked to an OU that contains the **computer accounts**, not the user accounts. That is why it is linked to the `Computers` OU.

### Implementation Steps

#### 1. Create the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Expanded **Forest: Pardhu.com > Domains > Pardhu.com > DC01-Practice**.
- Right-clicked the **Computers** OU and chose **Create a GPO in this domain, and Link it here...**
- Named the GPO `automatic screen lock`.

#### 2. Edit the GPO
- Right-clicked `automatic screen lock` and chose **Edit**.
- Went to **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options**.
- Opened **Interactive logon: Machine inactivity limit**.
- Ticked **Define this policy setting** and set it to **30 seconds**.
- Clicked **Apply** and **OK**.

#### 3. Apply the policy on the client
On the Windows 11 client, from an elevated Command Prompt:

```cmd
gpupdate /force
```

Then restarted the computer, because some computer-side settings are applied at startup.

### Testing and Verification

1. Signed in to the Windows 11 client with a domain account.
2. Ran `gpupdate /force` and restarted.
3. Signed in again and left the computer idle (no mouse or keyboard input).
4. After **30 seconds**, the screen locked automatically and the sign-in screen appeared.

---

## User-Side vs. Computer-Side Policy

The two labs show the main targeting rule in Group Policy: where the GPO is linked depends on which half of the GPO holds the setting.

| | Lab 1: Wallpaper | Lab 2: Screen Lock |
|---|------------------|--------------------|
| GPO section | User Configuration | Computer Configuration |
| Applies to | User accounts | Computer accounts |
| Linked OU | `Users` | `Computers` |
| Applied at | User sign-in | Computer startup |

---

## Skills Demonstrated

- Creating and linking GPOs with Group Policy Management
- Understanding user-side vs. computer-side policy and OU targeting
- Using Administrative Templates to configure the user desktop
- Configuring Security Options (Interactive logon: Machine inactivity limit)
- Publishing a file through the `NETLOGON` share and referencing it by UNC path
- Forcing policy refresh with `gpupdate /force`
- Verifying policy with `gpresult`
- Testing on a domain-joined Windows 11 client

---

## Author

**Pardha Saradhi Aradhyula**
[LinkedIn](https://www.linkedin.com/in/pardhasaradhiaradhyula) | [GitHub](https://github.com/aradhyulapardhasaradhi1)
