# Project 3: Active Directory Security Administration and Group Policy

**Focus:** Organizational units, role-based groups, least-privilege delegation, authorization testing, and workstation hardening  
**Environment:** `corp.local` on Windows Server 2025 DC01; domain-joined Windows 11 (`KBEHNAM`)

## Objective

Organize domain objects, grant Help Desk staff narrowly scoped password-reset permissions, test both authorized and unauthorized operations, and deploy a centrally managed workstation inactivity policy.

## OU and group design

```text
corp.local
├── Corp Users       (Karim, TestEmployee)
├── IT               (HelpDesk, ITAdmin)
├── Workstations     (KBEHNAM)
├── Servers          (lab OU)
├── Security Groups  (HelpDesk-Team, IT-Admins)
└── Domain Controllers (DC01 remains here)
```

Created two **Global Security** groups:

- `HelpDesk-Team`, containing the `HelpDesk` account.
- `IT-Admins`, containing `ITAdmin`. This group was **not** automatically made a Domain Admin.

An OU organizes objects and provides a scope for delegation and GPO links; an OU by itself does not grant privileges. Group membership and actual ACL entries determine delegated access.

## Least-privilege delegation

On DC01, used **Active Directory Users and Computers → Corp Users → Delegate Control** to grant `HelpDesk-Team` password-reset permissions over descendant user objects in **Corp Users**, not across the whole domain.

Verified the permission entry in **Advanced Security Settings for Corp Users** as an explicit **Allow / Reset password** entry applying to descendant user objects.

RSAT was installed on Windows 11 so the `CORP\HelpDesk` account could run `dsa.msc` remotely. RSAT is a management tool; it does not itself grant privileges.

### Authorization tests

| Test | Expected | Observed |
|---|---|---|
| `CORP\HelpDesk` resets an account in `Corp Users` | Allowed | Successful |
| `CORP\HelpDesk` attempts to reset `ITAdmin` in the `IT` OU | Denied | Access Denied |

An initial successful test used `Karim`. A later evidence capture used the dedicated `TestEmployee` account. The `Password never expires` setting was removed where necessary to allow the **must change password at next logon** option.

**Security conclusion:** Both positive and negative tests demonstrated that HelpDesk's delegated reset ability was limited to the intended OU.

## Workstation Group Policy

Created the GPO **Workstation Security Baseline** and linked it to the **Workstations** OU containing `KBEHNAM`.

Configured:

```text
Computer Configuration
  → Policies
  → Windows Settings
  → Security Settings
  → Local Policies
  → Security Options
  → Interactive logon: Machine inactivity limit = 300 seconds
```

This computer-scoped setting specifies a five-minute inactivity lock threshold.

### Group Policy troubleshooting

The first policy refresh failed with a clock synchronization error. Time diagnostics against DC01 initially showed an offset of approximately **10,866 seconds** (about three hours).

Investigated time zones, local/UTC clocks, and Windows Time Service behavior using:

```cmd
w32tm /stripchart /computer:192.168.56.10 /samples:5 /dataonly
w32tm /resync /rediscover
gpupdate /force
```

After troubleshooting and restarting/synchronizing the VMs, the measured offset was approximately **25 seconds**, within the usual five-minute Kerberos clock-skew tolerance. A time-zone change alone was **not** proven to be the fix.

### Verification

On Windows 11:

```cmd
gpresult /r /scope computer
```

Confirmed that **Workstation Security Baseline** and **Default Domain Policy** appeared under *Applied Group Policy Objects*.

Then ran:

```powershell
Get-ItemPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name InactivityTimeoutSecs
```

Observed:

```text
300
```

**Verified:** GPO applied and expected registry setting present.  
**Not yet documented as verified:** An observed automatic lock after five minutes of inactivity. That behavioral test remains a recommended follow-up.

## Evidence

| File | Evidence |
|---|---|
| [01-organizational-units.png](Screenshots/01-organizational-units.png) | OU structure |
| [02-security-groups.png](Screenshots/02-security-groups.png) | Global security groups |
| [03-helpdesk-group-members.png](Screenshots/03-helpdesk-group-members.png) | HelpDesk membership |
| [04-helpdesk-delegation.png](Screenshots/04-helpdesk-delegation.png) | Explicit reset-password permission on Corp Users |
| [05-password-reset-success.png](Screenshots/05-password-reset-success.png) | Authorized reset of TestEmployee |
| [06-password-reset-denied.png](Screenshots/06-password-reset-denied.png) | Denied reset of ITAdmin |
| [07-gpo-configuration.png](Screenshots/07-gpo-configuration.png) | 300-second GPO setting on DC01 |
| [08-gpo-applied.png](Screenshots/08-gpo-applied.png) | `gpresult` confirms GPO application |
| [09-inactivity-policy.png](Screenshots/09-inactivity-policy.png) | Registry value `InactivityTimeoutSecs=300` |
| [10-time-sync-verification.png](Screenshots/10-time-sync-verification.png) | Final clock-offset measurements |

## Security lessons

1. **Least privilege:** A Help Desk account can carry out assigned duties without Domain Admin rights.
2. **Authorization testing:** Both an allowed action and a denied action are needed to validate a permission boundary.
3. **Centralized hardening:** A computer-scoped GPO can enforce settings across workstations in a targeted OU.
4. **Dependencies matter:** DNS, domain trust, and synchronized time can affect Group Policy processing.
5. **Evidence over assumptions:** Verified the GPO through `gpresult` and the registry rather than relying only on its configuration in DC01.

## Next improvements

- Observe and document the actual five-minute workstation lock.
- Enable appropriate audit policy and investigate password-reset events (for example, Windows Security Event ID 4724 where auditing is configured).
- Investigate GPO changes and group membership changes with Windows Security logs and Splunk.

## Skills demonstrated

Active Directory OUs · Global Security Groups · ACL Delegation · Least Privilege · RSAT · GPO · Kerberos Time Troubleshooting · `gpresult` · PowerShell
