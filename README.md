# Group Policy Object (GPO) Labs

This repository collects my Group Policy labs in an Active Directory domain. Each lab uses a Group Policy Object (GPO) to enforce one setting in the domain. All labs are part of my [Active Directory Home Lab](README.md) on VMware Workstation Pro.

| # | Lab | GPO name | Scope | Setting type |
|---|-----|----------|-------|--------------|
| 1 | [Enforcing a Company Desktop Wallpaper](#lab-1-enforcing-a-company-desktop-wallpaper) | `wallpaper` | `DC01-Practice > Users` OU | User-side |
| 2 | [Automatic Screen Lock (Machine Inactivity Limit)](#lab-2-automatic-screen-lock-machine-inactivity-limit) | `automatic screen lock` | `DC01-Practice > Computers` OU | Computer-side |
| 3 | [Account Lockout Policy](#lab-3-account-lockout-policy) | `account lockout` | `Pardhu.com` domain (also `DC01-Practice > Computers` OU) | Computer-side (Account Policies) |
| 4 | [Control Panel Restriction](#lab-4-control-panel-restriction) | `control panel` | `DC01-Practice > Users` OU | User-side |
| 5 | [Login Message (Logon Banner)](#lab-5-login-message-logon-banner) | `login message` | `DC01-Practice > Computers` OU | Computer-side |

---

## Table of Contents

1. [Lab Environment](#lab-environment)
2. [Lab 1: Enforcing a Company Desktop Wallpaper](#lab-1-enforcing-a-company-desktop-wallpaper)
3. [Lab 2: Automatic Screen Lock (Machine Inactivity Limit)](#lab-2-automatic-screen-lock-machine-inactivity-limit)
4. [Lab 3: Account Lockout Policy](#lab-3-account-lockout-policy)
5. [Lab 4: Control Panel Restriction](#lab-4-control-panel-restriction)
6. [Lab 5: Login Message (Logon Banner)](#lab-5-login-message-logon-banner)
7. [User-Side vs. Computer-Side Policy](#user-side-vs-computer-side-policy)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Author](#author)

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

## Lab 3: Account Lockout Policy

### Overview

This lab configures a GPO that locks a domain account after too many failed sign-in attempts. It protects against password guessing (brute-force) attacks.

| Item | Details |
|------|---------|
| Goal | Lock a domain account after repeated wrong passwords |
| GPO name | `account lockout` |
| Linked to | `Pardhu.com` (domain root); also linked to `DC01-Practice > Computers` OU |
| Security filtering | Authenticated Users |
| Policy setting | Account Lockout Policy (Computer Configuration) |
| Target | Domain user signing in on the Windows 11 Enterprise client |

**Why it matters:** Without a lockout limit, an attacker can try unlimited passwords against an account. A lockout policy stops the guessing after a few failures. It is also one of the most common helpdesk tickets ("my account is locked"), so knowing how it works and how to unlock an account is a core support skill.

### Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy |
| Account lockout threshold | **3 invalid logon attempts** |
| Account lockout duration | **0** (the account stays locked until an administrator unlocks it) |
| Reset account lockout counter after | **10 minutes** |
| Allow Administrator account lockout | **Enabled** |

![Account Lockout Policy settings in the Group Policy Management Editor](images/account-lockout-policy-settings.png)

> **Note:** Account policies for domain accounts (password, lockout and Kerberos settings) take effect when they are set in a GPO linked to the **domain root**. That is why the `account lockout` GPO is linked to `Pardhu.com`. A link to an OU alone does not change the lockout rules for domain accounts.

### Implementation Steps

#### 1. Create and link the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Created a GPO named `account lockout` and linked it to the domain `Pardhu.com`.
- In the **Scope** tab, confirmed the links are enabled and **Authenticated Users** is in Security Filtering.

![The account lockout GPO and its links in Group Policy Management](images/account-lockout-gpo-scope.png)

#### 2. Edit the GPO
- Right-clicked `account lockout` and chose **Edit**.
- Went to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**.
- Set **Account lockout threshold** to **3 invalid logon attempts**.
- Set **Account lockout duration** to **0** so only an administrator can unlock the account.
- Set **Reset account lockout counter after** to **10 minutes**.
- Set **Allow Administrator account lockout** to **Enabled**.

#### 3. Apply the policy
Refreshed Group Policy from an elevated Command Prompt on the Domain Controller and on the Windows 11 client:

```cmd
gpupdate /force
```

### Testing and Verification

1. On the Windows 11 client, entered a wrong password for a domain user (`virat kohli`) until the limit was reached.
2. The sign-in screen showed: **"The referenced account is currently locked out and may not be logged on to."**

![Windows 11 sign-in screen showing the account is locked out](images/account-lockout-test-result.png)

### Result

The account was locked after the failed attempts, which confirms that the GPO is applied to the domain and that the lockout threshold works as configured.

### Unlocking the account (helpdesk task)

Because the lockout duration is `0`, an administrator has to unlock the account:
1. On DC01, open **Active Directory Users and Computers**.
2. Find the user, open **Properties > Account** and tick **Unlock account**.
3. Click **Apply** and **OK**, then ask the user to sign in again.

---

## Lab 4: Control Panel Restriction

### Overview

This lab uses a GPO to stop domain users from opening Control Panel and Windows Settings on a Windows 11 client.

| Item | Details |
|------|---------|
| Goal | Block standard users from changing system settings |
| GPO name | `control panel` |
| Linked to | `DC01-Practice > Users` OU |
| Policy setting | Prohibit access to Control Panel and PC settings (User Configuration) |
| Target | Domain user signing in on the Windows 11 Enterprise client |

**Why it matters:** Users who can change network, display or software settings create helpdesk tickets and security risks. Restricting Control Panel and Settings is a common desktop lockdown control, and a GPO applies it to every user in an OU at once.

### Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | User Configuration > Policies > Administrative Templates > Control Panel |
| Policy name | **Prohibit access to Control Panel and PC settings** |
| State | **Enabled** |
| Scope | Users in the `DC01-Practice/Users` OU |

When enabled, this policy stops `Control.exe` and `SystemSettings.exe` from starting, so users cannot open Control Panel or PC settings.

![Prohibit access to Control Panel and PC settings set to Enabled in the Group Policy Management Editor](images/control-panel-gpo-settings.png)

This is a **user-side** setting, so the GPO is linked to the OU that contains the **user accounts**.

### Implementation Steps

#### 1. Create the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Right-clicked the **Users** OU and chose **Create a GPO in this domain, and Link it here...**
- Named the GPO `control panel`.

#### 2. Configure the policy
- Right-clicked the `control panel` GPO and chose **Edit**.
- Went to **User Configuration > Policies > Administrative Templates > Control Panel**.
- Opened **Prohibit access to Control Panel and PC settings** and selected **Enabled**.
- Clicked **Apply** and **OK**.

#### 3. Apply the policy on the client
On the Windows 11 client, from Command Prompt:

```cmd
gpupdate /force
```

Then signed in with a domain user from the `Users` OU.

### Testing and Verification

1. Signed in to the Windows 11 client with a domain user from the `Users` OU.
2. Tried to open Control Panel / Settings.
3. A **Restrictions** message appeared: **"This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator."**

![Restrictions message shown on the Windows 11 client](images/control-panel-restriction-message.png)

### Result

The user was blocked from opening Control Panel and PC settings, which confirms that the GPO is linked to the correct OU and the policy works as configured.

---

## Lab 5: Login Message (Logon Banner)

### Overview

This lab uses a GPO to show a notice to everyone who tries to sign in to a domain computer. The user has to click **OK** before the sign-in screen appears.

| Item | Details |
|------|---------|
| Goal | Show an "authorized users only" message before sign-in |
| GPO name | `login message` |
| Linked to | `DC01-Practice > Computers` OU |
| Policy settings | Interactive logon: Message title for users attempting to log on; Interactive logon: Message text for users attempting to log on |
| Target | Windows 11 Enterprise client joined to the domain |

**Why it matters:** A logon banner is a common security and compliance control. It tells users that the computer belongs to the organization and that only authorized users may sign in, and a GPO shows the same message on every computer in an OU.

### Policy Configuration

| Setting | Value |
|---------|-------|
| Policy path | Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options |
| Message title | `pardhu.com-computers` |
| Message text | `this is under pardhu.com domain, only authorized users can login` |
| Scope | Computers in the `DC01-Practice/Computers` OU |

![Message title and message text set in the Group Policy Management Editor](images/login-message-gpo-settings.png)

This is a **computer-side** setting, so the GPO is linked to the OU that contains the **computer accounts**.

### Implementation Steps

#### 1. Create the GPO
- Opened **Group Policy Management** (Server Manager > Tools).
- Right-clicked the **Computers** OU and chose **Create a GPO in this domain, and Link it here...**
- Named the GPO `login message`.

#### 2. Configure the policy
- Right-clicked the `login message` GPO and chose **Edit**.
- Went to **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options**.
- Opened **Interactive logon: Message title for users attempting to log on** and set it to `pardhu.com-computers`.
- Opened **Interactive logon: Message text for users attempting to log on** and set it to `this is under pardhu.com domain, only authorized users can login`.
- Clicked **Apply** and **OK** on each setting.

#### 3. Apply the policy on the client
On the Windows 11 client, from an elevated Command Prompt:

```cmd
gpupdate /force
```

Then restarted the computer, because computer-side settings are applied at startup.

### Testing and Verification

1. Restarted the Windows 11 client after `gpupdate /force`.
2. Before the sign-in screen, the message **"pardhu.com-computers"** appeared with the text **"this is under pardhu.com domain, only authorized users can login"** and an **OK** button.

![Login message shown on the Windows 11 client before sign-in](images/login-message-client.png)

### Result

The client showed the logon banner before sign-in, which confirms that the GPO is linked to the correct OU and the policy works as configured.

---

## User-Side vs. Computer-Side Policy

The labs show the main targeting rule in Group Policy: where the GPO is linked depends on which half of the GPO holds the setting and what kind of setting it is.

| | Lab 1: Wallpaper | Lab 2: Screen Lock | Lab 3: Account Lockout | Lab 4: Control Panel | Lab 5: Login Message |
|---|------------------|--------------------|------------------------|----------------------|----------------------|
| GPO section | User Configuration | Computer Configuration | Computer Configuration (Account Policies) | User Configuration | Computer Configuration |
| Applies to | User accounts | Computer accounts | Domain user accounts, domain-wide | User accounts | Computer accounts |
| Linked to | `Users` OU | `Computers` OU | Domain root `Pardhu.com` | `Users` OU | `Computers` OU |
| Applied at | User sign-in | Computer startup | When a sign-in attempt fails | User sign-in | Computer startup |

---

## Skills Demonstrated

- Creating and linking GPOs with Group Policy Management
- Understanding user-side vs. computer-side policy and OU targeting
- Using Administrative Templates to configure the user desktop
- Configuring Security Options (Interactive logon: Machine inactivity limit)
- Configuring Account Lockout Policy (threshold, duration, reset counter) and knowing why account policies must be linked at the domain root
- Troubleshooting and unlocking locked-out accounts in Active Directory Users and Computers
- Restricting user access to Control Panel and PC settings with Administrative Templates
- Showing a logon banner with the Interactive logon message title and text settings
- Publishing a file through the `NETLOGON` share and referencing it by UNC path
- Forcing policy refresh with `gpupdate /force`
- Verifying policy with `gpresult`
- Testing on a domain-joined Windows 11 client

---

## Author

**Pardha Saradhi Aradhyula**
[LinkedIn](https://www.linkedin.com/in/pardhasaradhiaradhyula) | [GitHub](https://github.com/aradhyulapardhasaradhi1)
