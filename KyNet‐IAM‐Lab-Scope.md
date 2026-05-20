

Start

I wanted to create a lab to get some hands-on experience with tools that are actually used in a real environment.  It is time to put all the theory that I have learned from my Bachelor's Degree program, Sec+, and AZ900 certification to the test.  My plan was to set up an Active Directory environment that would simulate an on-premises work environment.  For this I would use VirtualBox to keep it separate from the cloud environment. After that I wanted some practice with the fundamental operations like setting up users, resetting passwords, changing policies and creating a full organization unit structure.  I wanted to learn the GUI as well as PowerShell commands.  

After the foundation was set, I wanted to link this environment with other applications that could be used in a real-world setting.  I chose to incorporate Keycloak and Wazuh.  Keycloak is an IAM tool that acts as a central hub for things like SSO, MFA, social logins, identity brokering, RBAC, and user federation.  This tool saves users time by allowing access to multiple applications securely without logging in repeatedly.  It is also a benefit to employers because it is free!

The next tool to set up is Wazuh.  Wazuh is a free, open-source SIEM (Security Information & Event Management).  While using SIEMs may not be a duty performed by IAM analysts in every organization, I found it to be a valuable tool to monitor activity within the Active Directory server.  The SIEM can be configured to detect different types of activity and alert users via the Wazuh dashboard.  Some relevant alerts that I tested include multiple failed logins, account lockout, privilege escalation and file modifications.  This alerts admins to any unwanted or unsecure behavior within their system. 
After those tools, I thought it wise to shift this ‘on-prem’ setup to the cloud.  I would use Azure Entra ID.  This feels like a real-world scenario that several companies have gone through or will go through.  The cloud is taking over!

End
