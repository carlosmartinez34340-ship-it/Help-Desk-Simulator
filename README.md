# Help-Desk-Simulator
Help Desk Simulator for documentation and practice
Task: Creating a simulated ticketing system by creating and resolving tickets for users as Help Desk. As well as, creating a Windows server, users, and VMs.

1. osTicket for tickets and documentation 
2. Create Windows server for admin access over users
3. Create users and VMs
4. Make tickets in osTicket for as user
5. view tickets as Help Desk & complete tickets

<img width="851" height="897" alt="image" src="https://github.com/user-attachments/assets/02e993cc-18b4-4eac-828e-22d51ab9c6f4" />



Issues: 

Oracle VM Windows Server on RUN shows no bootable medium

Lessons Learned:

Insure Iso file is attached to primary port 

## Step 1: Creation of VMs, Users, Windows Server, and osTicket

### 2022 Windows Server VM

<img width="1018" height="685" alt="image" src="https://github.com/user-attachments/assets/a3627953-2be7-4309-b1fe-74905333f31b" />


---

### Windows VM as user David Finn - Dfinn49-

<img width="1826" height="766" alt="image" src="https://github.com/user-attachments/assets/8f3c91f2-8e7f-4d84-a15a-eae106793e16" />


### Physical Windows 11 machine as user Ava Summers

## Step 2: Turn Windows Server into Domain Controller and setting a static IP address  

<img width="1020" height="779" alt="image" src="https://github.com/user-attachments/assets/7738639c-aa61-43e6-a4d3-19d0f36e64f3" />

Windows server needs to be a Domain Controller to manage user accounts, computers, and security through a network

---

<img width="765" height="454" alt="image" src="https://github.com/user-attachments/assets/b1b25914-c564-494d-96f5-0cd34b1d77d4" />


By setting the IP address as static domain clients know where to find the domain controller

---


Add the Windows 11 machine to Domain Controller

<img width="1020" height="826" alt="image" src="https://github.com/user-attachments/assets/5086a473-98bc-469e-b14e-56789f2acb98" />



