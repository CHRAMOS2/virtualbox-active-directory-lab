# Active Directory & Access Control Home Lab (`LAB.local`)

## Overview
This project documents an **Active Directory Domain Services (AD DS)** lab built in **Oracle VirtualBox** using a **Windows Server** Domain Controller (`DC01`) and a **Windows 11** client workstation. The lab covers virtual machine setup, static IP/DNS configuration, domain promotion, Organizational Units (OUs), users and security groups, domain joining, shared folder permissions, and network drive mapping.

## Thought Process & Architecture Notes
* **Static IP Outside DHCP Scope:** Before promoting `DC01` to a Domain Controller, I checked the VirtualBox DHCP server bounds and selected a static IPv4 address outside that range (for example, moving from `192.168.56.101` to `192.168.56.10` with subnet mask `255.255.255.0`) and set Preferred DNS to that same IP. Domain controllers rely on consistent IP addressing and accurate DNS resolution so clients can locate the domain reliably.
* **Dual Network Adapters:** Configuring both a **Host-Only** adapter and a **NAT** adapter on the VMs lets local lab traffic stay isolated on the virtual network while still supporting external downloads/updates when needed.
* **Structured Directory Organization:** Separating `Accounts` and `Groups` OUs under `LAB.local` keeps user identities distinct from access groups (`Finance`, `HR`, `Comm`, `Medical`, `IT`), making membership audits and role assignments cleaner to manage.
* **Share + NTFS Permission Alignment & Mapped Drives:** Creating department folders under `C:\Shared` on the server, applying group-level Share and NTFS permissions, and mapping network drives (such as `\\LAB.LOCAL\HR`) from the Windows 11 client models real-world file access workflows.
* **Credential & Key Hygiene:** Test passwords and generic setup keys used during build steps are omitted from this documentation as a security best practice.

## Step-by-Step Build Guide

### 0. Download the following files
1. Download [Oracle VirtualBox and Extension Pack](https://www.virtualbox.org/wiki/Downloads) <img width="1892" height="979" alt="image" src="https://github.com/user-attachments/assets/82f6dbdf-c636-4b1e-9698-98c4d01180a2" />

2. Download [Download Windows 11 Disk Image (ISO) for x64 devices](https://www.microsoft.com/en-us/software-download/windows11) <img width="1889" height="974" alt="image" src="https://github.com/user-attachments/assets/6c5054b3-321e-46db-b209-952ca18a9175" />

3. Download [Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022)  <img width="1897" height="984" alt="image" src="https://github.com/user-attachments/assets/fc97518e-93d7-495a-b208-e3278c990b6d" />


### 1. VirtualBox & Guest Additions Setup
1. Install **Oracle VirtualBox** and the **Oracle VirtualBox Extension Pack**.
2. Create a new VM named `Windows 11` using the `windows 11_client_x64` ISO, assign **6,000 MB** RAM and **4 CPUs**, set up the local account credentials, and finish creation.
3. Boot the `Windows 11` VM, complete initial setup, and select **Devices > Insert Guest Additions CD image** from the top toolbar.
4. Open **File Explorer**, open the mapped CD drive, and run `VBoxWindowsAdditions`.

### 2. Windows Server VM & Domain Promotion (`LAB.local`)
1. Create a new VM named `WindowsServer` in VirtualBox using the Windows Server 2022 evaluation ISO, uncheck unattended installation, allocate **10,000 MB** RAM and **3 CPUs**, and enable **Use EFI**.
2. Start the VM and send **Ctrl+Alt+Delete** via **Input > Keyboard > Insert Ctrl-Alt-Del**.
3. Open **Local Server**, click the computer name to change it to `DC01`, and restart.
4. Power down the VM and configure **Network** settings on both the Windows Server and Windows 11 VMs:
   * **Adapter 1:** Host-Only Adapter
   * **Adapter 2:** NAT
5. In VirtualBox Manager, go to **File > Tools > Network > DHCP Server**, note the lower bound, and choose a static IP outside that range (for example, `192.168.56.10`).
6. On `WindowsServer`, open Network Connections (`ncpa.cpl`), right-click **Ethernet > Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties**, set the static IPv4 address, subnet mask `255.255.255.0`, and set **Preferred DNS server** to that same static IP.
7. Open **Command Prompt** (`cmd`) and run `ipconfig` to verify the new static IP configuration.
8. In **Server Manager**, go to **Add Roles and Features**, install **Active Directory Domain Services**, then use the top notification warning to **Promote this server to a domain controller**.
9. Choose **Add a new forest**, enter root domain name `LAB.local`, set the DSRM password, complete installation, and allow the server to reboot.

### 3. OUs, Users, and Security Groups
1. On the server, open **Active Directory Users and Computers** (`dsa.msc`) from **Server Manager > Tools**.
2. Right-click `LAB.local` and create Organizational Units for `Accounts` and `Groups`.
3. Inside `Accounts`, create user accounts (such as `Jim Watkins` with logon `jWatkins` and `Pat Johnson`), verify `Domain Users` membership, and set initial/updated passwords as needed.
4. Inside `Groups`, create departmental groups: `Finance`, `HR`, `Comm`, `Medical`, and `IT`.
5. Open a user's properties, go to **Member Of > Add**, select the appropriate group name, check names, apply, and confirm the user appears under the group's **Members** tab.

### 4. Joining Windows 11 to `LAB.local`
1. On the `Windows 11` VM, open `ncpa.cpl`, open **IPv4 Properties** on **Ethernet**, and set the DNS server address to `DC01`'s static IP.
2. When applying Windows edition/activation changes offline, disconnect both network adapters temporarily via **Devices > Network**, apply the change, and reconnect both adapters.
3. Open **System Properties** (`sysdm.cpl`), select **Change**, enter **Domain: `LAB.LOCAL`**, authenticate with domain `Administrator` credentials, and restart the VM.
4. Check **Active Directory Users and Computers** on `DC01` to confirm the Windows 11 computer object appears under **Computers**.
5. Sign in to Windows 11 using a domain user's logon name and `LAB.LOCAL` domain context.

### 5. Shared Folders & Mapped Network Drives
1. On the server, open **File Explorer** to `C:\` and create a `Shared` folder containing department folders (`HR`, `Comm`, `Finance`, etc.) and subfolders (such as `HR forms` and `Resumes`).
2. Right-click a department folder (for example, `HR`) > **Properties > Sharing > Advanced Sharing**, check **Share this folder**, set the share name (`HR`), and configure **Permissions**.
3. Under the **Security** tab, click **Edit > Add**, select the matching group (`HR`), check names, grant **Modify** permission as required, and apply changes.
4. On the `Windows 11` client signed in as a domain user, open **File Explorer**, right-click **Network > Map network drive**, enter `\\LAB.LOCAL\HR`, and complete the mapping.
