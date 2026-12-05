# Help-Desk-Simulator  
Hands on lab demonstrating tier 1 help desk skills: Creating & setting up Active Directory Domain controller, creation of user windows account, connectivity of Windows user account to Active Directory computers and users, and documentation using ServiceNow


## Skills demonstrated
-Active Directory (passwords resets, lock/unlock user account, configure user attributes)<br>
-Troubleshooting and Validation <br>
-Clear communication with end user<br>
-Practice of realistic IT ticket life cycle<br>


## Lab Environment
Virtual Machines: Oracle VirtualBox <br>
Domain controller: Windows Server 2022<br>
Windows client: Windows 11<br>
Tickets: ServiceNow<br>
## Network
Domain Controller: 192.168.56.10 (static)<br>
Clients: Same range as Domain controller<br>
DNS points to Domain Controller<br>




<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/02e993cc-18b4-4eac-828e-22d51ab9c6f4" />



Issues: 

Oracle VM Windows Server on RUN shows no bootable medium

Lessons Learned:

Insure Iso file is attached to primary port 

## Step 1: Creation of VMs, Users, Windows Server, and osTicket

### 2022 Windows Server VM

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a3627953-2be7-4309-b1fe-74905333f31b" />


---

### Windows VM as user David Finn - Dfinn49-

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8f3c91f2-8e7f-4d84-a15a-eae106793e16" />


### Physical Windows 11 machine as user Ava Summers

## S  tep 2: Turn Windows Server into Domain Controller and setting a static IP address
Windows server needs to be a Domain Controller to manage user accounts, computers, and security through a network


<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/7738639c-aa61-43e6-a4d3-19d0f36e64f3" />



---
By setting the IP address as static domain clients know where to find the domain controller

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b1b25914-c564-494d-96f5-0cd34b1d77d4" />

---
Before adding the windows machine to the Domain Controller, the Windows machine has to point to the DNS.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/92efbcc3-36a6-404f-a78a-0d5ca8c0eba9" />

Add the Windows 11 machine to Domain Controller

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/5086a473-98bc-469e-b14e-56789f2acb98" />

Now that the windows 11 machine has been added, we can now check if Domain Controllers side and verify.
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/a2e1cc6c-833a-43af-80a8-0129925cab0d" />

<img width="349" height="126" alt="image" src="https://github.com/user-attachments/assets/4ea7a9a0-3705-4b62-b266-128e7a6e27ee" />



