# Hybrid Identity Lab: On-Prem Active Directory Synced to Microsoft Entra ID

A hands-on identity and access management (IAM) lab. I built an on-premises Active Directory domain, synced it to a Microsoft Entra ID tenant with Cloud Sync, then layered on MFA through Conditional Access, single sign-on (SSO), and a recurring access review.

## Overview

| Capability | What I did |
|---|---|
| Active Directory | Built a domain controller, an OU structure, and role-based security groups |
| Hybrid identity | Synced 6 users and 3 groups to Entra ID with Microsoft Entra Cloud Sync, scoped to one OU |
| MFA / Conditional Access | Created the policy **Require MFA - IT-Admins**, registered an authenticator app, and confirmed the sign-in prompts for a code |
| SSO | Configured SAML SSO for an enterprise app, assigned it to the Finance group, and confirmed the app tile appears in My Apps for a Finance user |
| Access reviews | Created a quarterly review of a cloud-only IT admin group, denied one user, and confirmed the removal was applied |

## Architecture

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | `DC01`, Windows Server 2022 Standard Evaluation (4 GB RAM, 2 vCPU, 50 GB disk) |
| On-prem domain | `lab.local` |
| Sync method | Microsoft Entra Cloud Sync (provisioning agent on DC01, password hash sync) |
| Cloud tenant | Fallen Stars (Microsoft Entra ID, with a 30-day P2 trial) |
| Identity governance | Entra access reviews (requires P2 or ID Governance licensing) |

**OU and group layout**

```
lab.local
└── Corp
    ├── Users    (6 user accounts)
    └── Groups   (Finance, HR, IT-Admins)
```

| Group | Members |
|---|---|
| IT-Admins | Shakz IT, Vibhav IT |
| Finance | Dennis Finance, Frank Finance |
| HR | Charlie HR, Dee HR |

The Entra tenant also has a cloud-only account for me (the lab owner and administrator), which is not part of the sync. That is why Entra shows 7 users while Active Directory has 6.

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

Before syncing, I added the tenant's `onmicrosoft.com` domain as an alternate UPN suffix in Active Directory and updated all six users to use it, so their on-prem sign-in names match the cloud.

**07. Synced users.** The six on-prem users appear in Entra ID after Cloud Sync runs. (The seventh account in the list is my cloud-only admin.)

![Entra synced users](screenshots/07-entra-synced-users.png)

**08. Synced groups.** Finance, HR, and IT-Admins synced as groups.

![Entra synced groups](screenshots/08-entra-synced-groups.png)

**09. Synced user signs in.** A user created on-prem signs in to the cloud with the synced account and password.

![Synced sign-in](screenshots/09-synced-signin.png)

### 3. MFA and SSO

**10. MFA through Conditional Access.** I created the Conditional Access policy **Require MFA - IT-Admins**, targeting the IT-Admins group. A member signs in with a password, then is prompted for the code from the authenticator app.

![MFA prompt](screenshots/10-mfa-prompt.png)

**11. SSO through My Apps.** I added the Microsoft Entra SAML Toolkit from the gallery, filled in the SAML configuration, and assigned the Finance group. A Finance user (Dennis) sees the app tile in the My Apps dashboard. The toolkit's hosted demo site was down (HTTP 403) when I launched it, so I verified the Entra side (configuration, group assignment, and the tile in My Apps) but could not complete the sign-in on the app itself. See "What Broke."

![SSO My Apps](screenshots/11-sso-myapps.png)

### 4. Access review

Access reviews cannot remove members from a group that is synced from on-prem Active Directory, because membership is managed there. So I created a **cloud-only** security group, `IT-Admins-Review`, with Shakz IT, Vibhav IT, and Frank Finance (the user who should not have admin access), and reviewed that group.

**12. Access review created.** `IT-Admins Quarterly Review` targets `IT-Admins-Review`, recurs quarterly, and uses a selected reviewer. At creation, all 3 users show as *Not reviewed*.

![Access review created](screenshots/12-access-review-created.png)

**13. Review decisions.** After review: 2 approved (Shakz, Vibhav), 1 denied (Frank).

![Access review decisions](screenshots/13-access-review-decisions.png)

**14. Access removed.** With auto-apply enabled, the denied user (Frank) was removed from the group once the review was stopped. Only Shakz IT and Vibhav IT remain.

![Frank removed](screenshots/14-frank-removed.png)

## What Broke (and How I Fixed It)

| Problem | Cause | Fix |
|---|---|---|
| VM booted back into the Windows installer after a reset | Hard Disk was last in the VM's boot order, behind the ISO | Moved Hard Disk above Optical in the VM's boot order (and left unattended install off when creating the VM) |
| VM lagging and freezing | The VM was on a nearly full drive | Moved the VM to a larger HDD and closed other apps |
| No internet inside the VM | DNS was set to `127.0.0.1` with no forwarder | Added `10.0.2.3` as a DNS forwarder on DC01 |
| Sign-in failures | Typos in the tenant domain, and `LAB/Administrator` entered with a forward slash | Used the `DOMAIN\user` format and checked each UPN character by character |
| Provisioning agent wizard error (RemotingException) and an inactive agent | TLS 1.2 was not enabled for .NET on the server | Added the TLS 1.2 registry keys, restarted, and re-ran the wizard; the agent went active |
| Sync went into quarantine | The OU scope was entered as `Corp` instead of the full distinguished name | Re-entered the scope as `OU=Corp,DC=lab,DC=local` and restarted provisioning |
| P2 trial could not be started in the first tenant | The checkout's **Try now** button stayed disabled with a payment method on file | Moved the lab to a second tenant that already had the trial: added a new UPN suffix, reinstalled the agent against that tenant, and re-ran the sync |
| SAML Toolkit site returned 403 | Microsoft's hosted demo app was stopped; this was not an assignment problem | Confirmed the Finance assignment and the My Apps tile, and documented that the app-side sign-in could not be completed |
| Access review decisions not applied | Auto-apply only ran after the review ended | Clicked **Stop** on the review to end it and trigger apply, then confirmed Frank was gone from the group |

## Lessons Learned

- **Scope uses distinguished names.** Cloud Sync needs the full DN of an OU, not just its name. A short name misses the target and can cause quarantine.
- **Check the prerequisites first.** TLS 1.2 on the server, DNS and internet access, and licensing all need to be right before the agent install.
- **Match UPN suffixes to the tenant.** Users sync cleanly when the on-prem sign-in name uses a verified suffix. Switching tenants meant changing the suffix for every user.
- **Synced groups are managed on-prem.** Access reviews can only remove members from cloud-owned groups, so I reviewed a cloud-only group.
- **Access reviews need an action.** Decisions alone do not change membership. Auto-apply runs when the review ends, so verify the result in the group.
- **Snapshot before big changes.** The `AD-baseline` snapshot made it safe to experiment with sync settings.
- **Document as you go.** Capturing screenshots at each step made the troubleshooting and this write-up much easier.

## Skills Demonstrated

Active Directory, OUs and security groups, Microsoft Entra ID, Entra Cloud Sync, hybrid identity, UPN suffixes, MFA, Conditional Access, SSO (SAML), access reviews, least privilege, troubleshooting, technical documentation.
