Start

One of the main objectives of this lab was to get some hands-on time with the Active Directory envrinonment.  It is a fundamental pillar of an IAM workflow in many enterprise organizations.  I wanted to get familiar with the GUI as well as PowerShell commands to simplify and automate processes.  In doing this I would also understand why structures are set up they way they are to facilitate things like RBAC, least privilege, policies, and user lifecycles.

In this phase I built a complete on-premises Active Directory environment from scratch, modeled after how a real four-department company would set it up.

## Building the Domain

The domain is called `KyNet.local`, representing the fictional **KyNet Corporation**. DC-01 was promoted to Domain Controller, which means it now owns authentication for the entire environment.

<img width="700" height="550" alt="AD domain create" src="https://github.com/user-attachments/assets/e8bae894-ec42-4ad7-bebd-a3364f149578" />


I designed the Organization Unit 'OU' to mimic what a real-world scenario might look like within and organization.

```
KyNet.local
├── KyNet_Users
│   ├── HR
│   ├── Finance
│   ├── Engineering
│   └── IT_Admin
├── KyNet_Groups
├── KyNet_Computers
└── KyNet_Admins
```

This structure means that when I apply a security policy to the Finance OU, it only affects Finance users — not everyone in the company. That precision is what makes Group Policy useful.

## Help Desk Skills

Beyond the infrastructure setup, I used this phase to practice the day-to-day workflows that an IAM analyst or help desk professional does constantly:

- Password resets — single user and bulk across a group
- Unlocking locked accounts
- Enabling and disabling accounts
- Managing group memberships
- Onboarding and offboarding automation
- Reporting on inactive accounts


**I created some of the users via GUI.**


<img width="700" height="550" alt="update user info gui" src="https://github.com/user-attachments/assets/b422b99f-ded1-4fcf-9ba0-34efb8245847" />





**Also, in the GUI, I experimented with things like password resets, changing password policies, and other things like including a banner at login.**


<img width="750" height="500" alt="AD gui reset PW ADUC" src="https://github.com/user-attachments/assets/cc62d0cc-ff5a-4494-b15e-729a82f1c324" />



**Create Policies**

<img width="750" height="500" alt="AD PW policies" src="https://github.com/user-attachments/assets/e0262f95-8d11-4575-882e-658c13d44f9b" />



**Create Banner**

<img width="750" height="500" alt="login banner" src="https://github.com/user-attachments/assets/169ef7c7-fe79-440b-94f5-10180ff2f209" />



**Banner**

<img width="750" height="500" alt="AD banner example" src="https://github.com/user-attachments/assets/d1398324-0535-488e-8004-c1b23ba5a7ed" />

## Group Policy

Group Policy is how you enforce security rules across the entire domain without touching each machine individually. You define a policy, link it to an OU, and it applies to everyone in that OU automatically.

I created five Group Policy Objects:

| Policy | Who It Applies To | What It Does |
|--------|-------------------|-------------|
| Login Banner | Everyone | Legal warning displayed before login |
| Finance Security | Finance OU | Screen locks after 2 minutes, USB drives blocked |
| HR Security | HR OU | Control Panel access restricted |
| Engineering | Engineering OU | PowerShell execution allowed |
| Default Domain Policy | All users | 12-character minimum password, 90-day expiry, lockout after 5 failed attempts |

## **PowerShell**

PowerShell is a powerful tool in the IAM environments, especially **AD**.  So to learn some scripting, I wrote a PowerShell script that provisioned all 12 users across all four departments automatically. Each user got the right department attribute, was placed in the correct OU, and had a secure password set — all from a single script run.

<img width="1832" height="467" alt="image" src="https://github.com/user-attachments/assets/7e473a89-cf83-4ace-8f02-a17383bd7aed" />
<img width="1834" height="402" alt="image" src="https://github.com/user-attachments/assets/ca77306f-954c-40bc-8c54-6dec39e1d8a3" />
<img width="1837" height="429" alt="image" src="https://github.com/user-attachments/assets/a83b03fa-d7c7-468a-b84d-85ed98bffb65" />
<img width="1837" height="401" alt="image" src="https://github.com/user-attachments/assets/cb5f42d9-3504-48f5-ba65-7c53b436951b" />


The 12 users across four departments:

| Department | Users |
|------------|-------|
| HR | Sarah Mitchell, James Carter, Linda Torres |
| Finance | Robert Chen, Amanda Price, David Nguyen |
| Engineering | Marcus Johnson, Priya Patel, Tyler Brooks |
| IT Admin | Kyle Admin, Rachel Stone, Omar Hassan |



## Role-Based Access Control

Once the users existed, the next question was: who gets access to what?

I set up department file shares on DC-01 (MS01 would be best practice) and locked them down to security groups, not users.  This type of flow saves time in the future.

| Group            | \\HR | \\Finance | \\Engineering | \\IT_Admin |
|------------------|------|-----------|---------------|------------|
| GRP_HR           | ✓    | ✗         | ✗             | ✗          |
| GRP_Finance      | ✗    | ✓         | ✗             | ✗          |
| GRP_Engineering  | ✗    | ✗         | ✓             | ✗          |
| GRP_IT_Admin     | ✗    | ✗         | ✗             | ✓          |
| Kyle Admin       | ✓    | ✓         | ✓             | ✓          |


**File Share Access Example**

Signed in as s.mitchell from HR.  HR files shares can be accessed but no the Finance shares

<img width="1808" height="321" alt="image" src="https://github.com/user-attachments/assets/45b0101d-7ad8-4194-8d08-3ce8c321f3cd" />


## Real World Reporting
**Practice Exporting User information to .csv file for documentation**


<img width="2493" height="872" alt="image" src="https://github.com/user-attachments/assets/6bab6f43-87a2-41a3-8c10-554cbb6cb60f" />

<img width="537" height="442" alt="image" src="https://github.com/user-attachments/assets/3c6bc279-ca16-4452-bef0-b8cbfc32e8fe" />





# Top 15 Fundamental PowerShell Commands

| # | Command | Category | What It Does |
|---|---------|----------|--------------|
| 1 | `Get-ADUser -Identity <username> -Properties *` | User Management | Retrieves all properties for a user account — last logon, locked status, email, password info, and more |
| 2 | `Get-ADUser -Filter * -SearchBase "OU=HR,DC=KyNet,DC=local"` | User Management | Lists all users within a specific OU; foundational for scoped queries and reporting |
| 3 | `New-ADUser -Name "Jane Doe" -SamAccountName jdoe -AccountPassword (Read-Host -AsSecureString) -Enabled $true` | User Management | Creates a new AD user account; the starting point for any onboarding workflow |
| 4 | `Disable-ADAccount -Identity jdoe` | User Management | Disables a user account — the correct offboarding action; preferred over deletion to preserve audit history |
| 5 | `Unlock-ADAccount -Identity jdoe` | User Management | Unlocks a locked-out account; one of the most frequent day-to-day IAM tasks |
| 6 | `Set-ADAccountPassword -Identity jdoe -Reset -NewPassword (convertto-securestring "NEWPASSWORD123" -asplaintext -force)` | User Management | Resets a user's password; used in helpdesk and access recovery workflows |
| 7 | `Search-ADAccount -LockedOut` | Auditing | Returns all currently locked-out accounts across the domain in one command |
| 8 | `Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00` | Auditing | Finds accounts with no activity in 90+ days; critical for access reviews and compliance |
| 9 | `Get-ADUser -Filter * -Properties PasswordNeverExpires \| Where-Object {$_.PasswordNeverExpires -eq $true}` | Auditing | Flags accounts with non-expiring passwords — a common finding in security audits |
| 10 | `Get-ADGroupMember -Identity GRP_Finance` | Group Management | Lists all members of a security group; used constantly for access verification |
| 11 | `Get-ADPrincipalGroupMembership -Identity jdoe` | Group Management | Shows every group a user belongs to; essential for access reviews and least-privilege checks |
| 12 | `Add-ADGroupMember -Identity GRP_Finance -Members jdoe` | Group Management | Adds a user to a security group; core to RBAC provisioning workflows |
| 13 | `Remove-ADGroupMember -Identity GRP_Finance -Members jdoe` | Group Management | Removes a user from a group; used in offboarding and privilege de-escalation |
| 14 | `Get-GPO -All` | Group Policy | Lists all GPOs in the domain; starting point for any policy audit or troubleshooting session |
| 15 | `Export-Csv -Path C:\reports\output.csv -NoTypeInformation` | Reporting | Pipes any query result to a CSV file; essential for producing audit reports and documentation |