# Hybrid Identity Lab: On-Prem Active Directory Synced to Microsoft Entra ID

A hands-on identity and access management (IAM) lab. I built an on-premises Active Directory domain, synced it to a Microsoft Entra ID tenant with Cloud Sync, then layered on MFA, single sign-on (SSO), and a recurring access review.

## Overview

| Capability | What I did |
|---|---|
| Active Directory | Built a domain controller, an OU structure, and role-based security groups |
| Hybrid identity | Synced users and groups to Entra ID with Microsoft Entra Cloud Sync |
| MFA | Verified sign-in with an authenticator app code |
| SSO | Signed in to an enterprise app from the My Apps portal |
| Access reviews | Created a quarterly review of IT-Admins, then removed a user who should not have had access |

## Architecture

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | `DC01`, Windows Server 2022 Standard Evaluation (4 GB RAM, 2 vCPU, 50 GB disk) |
| On-prem domain | `lab.local` |
| Sync method | Microsoft Entra Cloud Sync (provisioning agent on DC01) |
| Cloud tenant | Fallen Stars (Microsoft Entra ID) |
| Identity governance | Entra access reviews (requires P2 / ID Governance licensing) |

**OU and group layout**

```
lab.local
└── Corp
    ├── Users    (7 user accounts)
    └── Groups   (Finance, HR, IT-Admins)
```

| Group | Members |
|---|---|
| IT-Admins | Shakz IT, Vibhav IT |
| Finance | Dennis Finance, Frank Finance |
| HR | Charlie HR, Dee HR |

Morgan Powell is the lab owner and administrator account.

## Steps

> Email addresses in the Entra screenshots are blurred.

### 1. Active Directory baseline (on-prem)

**01. Domain and domain controller.** `DC01` is a member of `lab.local`, running Windows Server 2022.

![Domain](screenshots/01-domain.png)

**02. OU structure.** A `Corp` OU with `Users` and `Groups` child OUs keeps the lab objects separate from the built-in containers. This also gives Cloud Sync a clean scope to target.

![OU structure](screenshots/02-ou-structure.png)

**03. IT-Admins group.** Members: Shakz IT and Vibhav IT.

![IT-Admins](screenshots/03-it-admins.png)

**04. Finance group.** Members: Dennis Finance and Frank Finance.

![Finance](screenshots/04-finance.png)

**05. HR group.** Members: Charlie HR and Dee HR.

![HR](screenshots/05-hr.png)

**06. VM snapshot.** I took an `AD-baseline` snapshot of DC01 so I could roll back if the sync configuration went wrong.

![Snapshot](screenshots/06-snapshot-ad-baseline.png)

### 2. Sync to Entra ID

**07. Synced users.** The seven on-prem users appear in Entra ID after Cloud Sync runs.

![Entra synced users](screenshots/07-entra-synced-users.png)

**08. Synced groups.** Finance, HR, and IT-Admins synced as groups.

![Entra synced groups](screenshots/08-entra-synced-groups.png)

**09. Synced user signs in.** A user created on-prem signs in to the cloud with the synced account.

![Synced sign-in](screenshots/09-synced-signin.png)

### 3. MFA and SSO

**10. MFA prompt.** After the password, the user is asked for the code from the authenticator app.

![MFA prompt](screenshots/10-mfa-prompt.png)

**11. SSO through My Apps.** A synced user opens the My Apps dashboard and launches the enterprise app (Microsoft Entra SAML Toolkit) without signing in again.

![SSO My Apps](screenshots/11-sso-myapps.png)

### 4. Access review

**12. Access review created.** `IT-Admins Quarterly Review` targets the `IT-Admins-Review` group, recurs quarterly, and uses selected reviewers. At creation, all 3 users show as *Not reviewed*.

![Access review created](screenshots/12-access-review-created.png)

**13. Review decisions.** After review: 2 approved, 1 denied.

![Access review decisions](screenshots/13-access-review-decisions.png)

**14. Access removed.** With auto-apply, the denied user (Frank) was removed from the group. Only Shakz IT and Vibhav IT remain.

![Frank removed](screenshots/14-frank-removed.png)

## What Broke (and How I Fixed It)

| Problem | Cause | Fix |
|---|---|---|
| VM kept booting back into the installer | The **Unattended install** checkbox was enabled when I created the VM | Recreated the VM with unattended install off, and removed the ISO from the boot path after setup |
| Ran out of disk space | The VM's disk was on a drive that was too small | Moved the VM to the HDD |
| Sign-in failures | Typos in sign-in names, and the `LAB\Administrator` slash entered the wrong way | Used the correct `DOMAIN\user` format and double-checked each UPN |
| Provisioning agent wizard error | TLS 1.2 was not enabled for .NET on the server | Added the TLS 1.2 registry keys, then re-ran the wizard |
| Objects went into quarantine | The sync scope was entered as `Corp` instead of the full distinguished name | Re-entered the scope as the full DN of the OU (`OU=Corp,DC=lab,DC=local`) |
| P2 trial would not activate | Card problems when starting the Entra ID P2 trial | Moved the lab to a second tenant |
| SAML Toolkit site returned 403 | Access to the enterprise app was not set up correctly for the signed-in user | Rechecked the app's user and group assignment and tested again |
| Access review decisions not applied | Auto-apply only ran after I clicked **Stop** on the review | Stopped the review to trigger apply, then confirmed the removal |

## Lessons Learned

- **Scope uses distinguished names.** Cloud Sync needs the full DN of an OU, not just its name. A short name silently misses the target and can cause quarantine.
- **Check the prerequisites first.** TLS 1.2 on the server, time sync, and licensing all need to be right before the agent install.
- **Snapshot before big changes.** The `AD-baseline` snapshot made it safe to experiment with sync settings.
- **Licensing shapes the lab.** Access reviews need P2 or ID Governance, so I planned tenant choice around that.
- **Access reviews need an action.** Decisions are not enough on their own. Auto-apply timing matters, and the result has to be verified in the group membership.
- **Document as you go.** Capturing screenshots at each step made the troubleshooting and this write-up much easier.

## Skills Demonstrated

Active Directory, OUs and security groups, Microsoft Entra ID, Entra Cloud Sync, MFA, SSO (SAML), access reviews, least privilege, troubleshooting, technical documentation.
