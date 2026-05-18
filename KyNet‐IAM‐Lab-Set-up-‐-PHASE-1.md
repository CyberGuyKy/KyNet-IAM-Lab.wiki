Start 

I built four VMs, each with a specific job:

**DC-01 — Domain Controller**
This is the brain of the on-premises environment. It runs Windows Server 2022 and hosts Active Directory, DNS, and Group Policy. Every other machine on the network looks to DC-01 for identity and authentication.

**MS01 — Member Server**
A second Windows Server 2022 machine that acts as a file server. This is where I set up the department file shares and tested access control making sure the right people could get to the right files, and everyone else got denied.

**UB01 — Ubuntu Server**
The Linux machine in the mix. This one ended up doing double duty. It would be running Keycloak (the identity provider) in Phase 3 and Wazuh (the SIEM) in Phase 4. Having a Linux server in the lab was intentional; real enterprise environments don't run on Windows alone.

**WS01 — Windows 11 Workstation**
The end-user machine. This is where I logged in as different employees to test whether the permissions and policies I configured actually worked from the user's perspective.


Setup 
* Download and Install Oracle VirtualBox application
* Download ISO file for appropriate operating system - WINDOWS, LINUX , ETC
* Create VM - Set up storage, ram and network settings
* Finish and Deploy
* After each setup or change take a snapshot to revert back to
* Repeat for each VM

Starting out


<img width="400" height="500" alt="VM sanp ms01" src="https://github.com/user-attachments/assets/d4ae0ec9-4cc1-40ac-876a-ec0cfa06be23" />





All VMS made - Screenshot taken after Keycloak setup


<img width="400" height="500" alt="VM snapshot" src="https://github.com/user-attachments/assets/704c5feb-708c-4b5d-a0d8-169bb73d24c1" />



System

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/c62c0c28-39d9-4e19-af44-cd388a01fa92" />



Network


<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/a3e2ece1-f8a7-4b61-b4e0-b4ec357c1846" />

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/aa086203-2155-4dff-b2c2-66e6a106bfff" />


