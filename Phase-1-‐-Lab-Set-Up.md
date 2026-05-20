## Start 

I built four VMs, each with a specific job:

**DC-01 — Domain Controller**
This is the brain of the on-premises environment. It runs Windows Server 2022 and hosts Active Directory, DNS, and Group Policy. Every other machine on the network looks to DC-01 for identity and authentication.

**MS01 — Member Server**
A second Windows Server 2022 machine that acts as a file server. This is where I set up the department file shares and tested access control making sure the right people could get to the right files, and everyone else got denied.

**UB01 — Ubuntu Server**
The Linux machine in the mix. This one ended up doing double duty. It would be running Keycloak (the identity provider) in Phase 3 and Wazuh (the SIEM) in Phase 4. Having a Linux server in the lab was intentional; real enterprise environments don't run on Windows alone.

**WS01 — Windows 11 Workstation**
The end-user machine. This is where I logged in as different employees to test whether the permissions and policies I configured actually worked from the user's perspective.


## Setup 
* Download and Install Oracle VirtualBox application
* Download ISO file for appropriate operating system - WINDOWS, LINUX , ETC
* Create VM - Set up storage, ram and network settings
* Finish and Deploy
* After each setup or change take a snapshot to revert back to
* Repeat for each VM

## Networking

All four machines are on an internal host-only network: `192.168.56.0/24`. This means they can talk to each other but are isolated from my home network — just like a corporate LAN behind a firewall.

| Machine | IP Address | Role |
|---------|------------|------|
| DC-01 | 192.168.56.10 | Domain Controller |
| MS01 | 192.168.56.20 | File Server |
| UB01 | 192.168.56.30 | Keycloak / Wazuh |
| WS01 | 192.168.56.40 | Workstation |

Getting the networking right was the first real troubleshooting challenge. MS01 had its network adapters installed in the wrong order, which caused internet connectivity to route incorrectly. Diagnosing that taught me a lot about how VirtualBox handles adapter priority.  There was no class or book to troubleshoot this, it took being resourceful on the internet to find solutions and simply trying different things


When the MS01 machine was not getting internet access we had to forward DNS requests through DC01 and back.  DC01 acted as a central DNS hub.


<img width="1910" height="397" alt="PS network forward from DC01" src="https://github.com/user-attachments/assets/7be0dc8e-735f-4bbc-a3ee-9ddd82684872" />


Through troubleshooting I also realized that MS01 had its network adapters setup wrong.  After I fixed that in the VM network settings, I had to reconfigure the IP address within the machine. It was incorrectly assigned creating a duplicate address detection that flagged the host-only adapter as tentative.  I had to let VirtualBox handle the NAT adapter through DHCP and set the static IP in the host-only adapter.


<img width="765" height="81" alt="PS tentative IP" src="https://github.com/user-attachments/assets/f4197a6a-d398-4df8-8e2d-5c6b5a910cfb" />

<img width="624" height="309" alt="PS change network IP" src="https://github.com/user-attachments/assets/292f293e-db81-4812-8427-bbf416bb228b" />

<img width="796" height="62" alt="ip config" src="https://github.com/user-attachments/assets/843b1da4-03c9-498b-b53e-d7a3ab81f9b8" />


<img width="765" height="85" alt="preferred IP" src="https://github.com/user-attachments/assets/9e4129a5-afb1-437b-9579-5a769653557b" />


 


Starting out


<img width="400" height="500" alt="VM sanp ms01" src="https://github.com/user-attachments/assets/d4ae0ec9-4cc1-40ac-876a-ec0cfa06be23" />





All VMS made - Screenshot taken after Keycloak setup


<img width="400" height="500" alt="VM snapshot" src="https://github.com/user-attachments/assets/704c5feb-708c-4b5d-a0d8-169bb73d24c1" />



System

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/c62c0c28-39d9-4e19-af44-cd388a01fa92" />



Network


<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/a3e2ece1-f8a7-4b61-b4e0-b4ec357c1846" />

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/aa086203-2155-4dff-b2c2-66e6a106bfff" />


