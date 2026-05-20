
# Phase 3 — Keycloak SSO & MFA
---

## The Problem This Phase Solves

At the end of Phase 2, KyNet Corporation has 12 users, all managed in Active Directory. But what happens when the company starts using web applications? Or cloud services? Active Directory wasn't designed to authenticate users into modern web apps natively.


I chose Keycloak as the **Identity Provider** to work with because it is free, open-source and would provide solutions for SSO and MFA.  It supports LDAP to sync with AD, SAML to confirm user and roles, and OpenID Connect via OAuth2.0 so it can enable SSO between KyNet directory and any connected application.

## Setting Up Keycloak

Keycloak runs on UB01, the Ubuntu server. The setup involved installing Java 21, downloading Keycloak 26.6.1, and configuring it as a system service so it starts automatically and runs under a dedicated service account.

That last part matters more than it sounds. Running services under dedicated accounts, not as root under your personal account.  It is a basic security principle. If that service gets compromised, the blast radius is limited.


**Java Install**

*sudo apt-get install -y openjdk-21-jdk*

**Keycloak Download**

*cd /opt*
*sudo wget https://github.com/keycloak/keycloak/releases/download/26.1.4/keycloak-26.1.4.tar.gz*

**Next Steps - Unzip, create user an update permissions, update config file, create .service, and start keycloak.**

**UNZIP**

<img width="1000" height="250" alt="CLI KC unzip chown" src="https://github.com/user-attachments/assets/795aa00b-7e8e-4faa-a2a5-07899f1f5725" />

**keycloak.config**

<img width="975" height="536" alt="KC config" src="https://github.com/user-attachments/assets/f03c5131-c47e-4c65-a729-411813498561" />

**Keycloak Running**

<img width="975" height="536" alt="keycloak running" src="https://github.com/user-attachments/assets/2586e196-bf57-4c30-aff8-f3c4b4fec20f" />


**[IP Address]:[Port]/realms/[client]/login in url to login**


<img width="975" height="536" alt="KC login" src="https://github.com/user-attachments/assets/654fda86-7784-4ca8-9b69-b07154f66a15" />


## GUI Set up

**Keycloak Dashboard**

<img width="975" height="536" alt="keycloak dash" src="https://github.com/user-attachments/assets/7dc198f6-95a8-4d52-8832-1a0f348dee63" />

**Follow Prompts to configure User Federation From AD to Keycloak**

<img width="975" height="536" alt="keycloak config" src="https://github.com/user-attachments/assets/8c419e97-76b2-4119-9a4d-4dcc8088045f" />


After this I set up a client for OpenID Connect and created a MFA workflow for each user.

**I was having issue with the One Time Password setup within Keycloak so I found a Linux CLI command to do it manually:**

**Command Line Interface BASH command  OTP**


<img width="975" height="536" alt="CLI OTP setup" src="https://github.com/user-attachments/assets/164a7fa1-f60c-4478-b114-a799fd2ba3e7" />

## **Login With MFA**


<img width="975" height="536" alt="image" src="https://github.com/user-attachments/assets/ee4decc2-449b-49c0-8d9c-6f7c9814f245" />

<img width="975" height="541" alt="image" src="https://github.com/user-attachments/assets/6c215413-31d7-4185-9719-0a8a2ec35841" />



# Troubleshooting
---

I ran into an issue early on where the URL to login would not connect.  I tried several commands to check network connection, etc...

**Solution**


What I found was that I typed a space at the end of the Client ID
In the URL it generated a %20 to represent the space.
I could not live with this so I completed restarted the setup to fix the extra space


<img width="975" height="536" alt="url space error" src="https://github.com/user-attachments/assets/f553c258-7bce-45ef-a522-93f051f5525d" />
<img width="975" height="536" alt="KC url error page" src="https://github.com/user-attachments/assets/68d94e23-9d6e-4f47-9cb3-451ab0e9e490" />

