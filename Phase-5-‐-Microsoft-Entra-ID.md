# Phase 5 — Hybrid Identity with Microsoft Entra ID

## Hybrid Identity Management ##

With the use of cloud becoming more widely used and accepted I thought it wise to get some time in with this tool as well.  I figured that many organizations at one point or another may be transitioning from On-Prem **Active Directory** environments to using the cloud.  This lab has allowed me time with the traditional Active Directory which several organizations still use and time with **Entra ID** (Microsoft's Cloud Azure's version of Active Directory).  Even better than experience with each is the opportunity to merge the two into a **hybrid environment**.



## Setting Up the Entra Tenant

The first step was creating a Microsoft Entra ID tenant, essentially KyNet's presence in Microsoft's cloud. I configured a native Global Administrator account to manage the hybrid identity setup.


## Installing and Configuring Cloud Sync

Entra Cloud Sync works by running a lightweight provisioning agent on DC-01. The agent's job is to watch Active Directory for changes and push them up to Entra ID in near real-time.

<img width="624" height="273" alt="Entra dash" src="https://github.com/user-attachments/assets/47dca8be-aa78-420d-9a99-97130f640e79" />

<img width="624" height="281" alt="entra tenant" src="https://github.com/user-attachments/assets/578d57de-8799-4f1d-912f-6bb142c83d9f" />

<img width="624" height="124" alt="PS entra verify" src="https://github.com/user-attachments/assets/2270b515-d173-459e-82e3-aa9626200d3a" />


The configuration involved:
- Installing the provisioning agent on DC-01
- Registering the agent with the Entra ID tenant
- Setting a scoping filter to sync only `OU=KyNet_Users,DC=KyNet,DC=local` — just the actual users, not computer accounts or admin objects
- Enabling password hash sync so cloud authentication would work

**Privsioning Agent**

<img width="624" height="397" alt="entra dl prov agent" src="https://github.com/user-attachments/assets/a40ecbbd-5dff-41c3-bbfe-ae5077f4f9a2" />


**Scoping Filter**

<img width="624" height="274" alt="entra scope ou only" src="https://github.com/user-attachments/assets/a75714f4-65f6-4587-942f-c382a9cb25b9" />

**Cloud Sync Config**

<img width="624" height="396" alt="entra configure" src="https://github.com/user-attachments/assets/4a60e016-730d-4fcc-8df4-093c9408764a" />

**Sync AD to Entra ID**

<img width="494" height="484" alt="entra AD to ID sync" src="https://github.com/user-attachments/assets/bb11c3b5-89d6-4f06-8764-7e8d81f97140" />


# Troubleshooting

## No Access!

**Problem:**
**Originally I was hit with a no access error.**

<img width="624" height="385" alt="entra no admin access" src="https://github.com/user-attachments/assets/72559744-0b6f-45ba-8625-598c1a290c18" />



**Fix:**
**I had to create an admin account to manage Entra ID within my existing Azure account.**


<img width="624" height="434" alt="entra create admin" src="https://github.com/user-attachments/assets/dccf6a6c-7d1e-4929-8f63-c77e98eeddd8" />




## The Full Picture

Across all five phases, KyNet went from four empty virtual machines to a monitored, federated, MFA-enforced enterprise IAM environment:

| Phase | What It Added |
|-------|--------------|
| 1 — Lab Setup | Infrastructure and networking |
| 2 — Active Directory | On-premises identity, RBAC, Group Policy |
| 3 — Keycloak | Federation, SSO, MFA |
| 4 — Wazuh | Security monitoring and alerting |
| 5 — Entra ID | Hybrid cloud identity |

Every component talking to every other component. Every security event being captured. Every user account managed from a single source of truth.

That's what enterprise IAM looks like.

* *Built with curiosity, persistence, lots of troubleshooting, and even more PowerShell scripts!* *


