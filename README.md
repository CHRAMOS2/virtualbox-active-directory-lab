# Active Directory Lab: Domain Architecture, Configuration & Access Control

## Overview
This project demonstrates the design, deployment, and configuration of an on-premises Active Directory Domain Services (AD DS) environment using Oracle VirtualBox. It covers configuring a Windows Server 2022 Domain Controller (`DC01`) for the domain `LAB.local`, establishing static IP and DNS networking, deploying a Windows 11 enterprise workstation, joining client machines to the domain, implementing Organizational Units (OUs), managing users and departmental security groups, and enforcing Role-Based Access Control (RBAC) via network share permissions and mapped network drives.

---

### 0. Download the Following Files

1. Download [Oracle VirtualBox and Extension Pack](https://www.virtualbox.org/wiki/Downloads)  
   <img width="1892" height="979" alt="Oracle VirtualBox and Extension Pack" src="https://github.com/user-attachments/assets/82f6dbdf-c636-4b1e-9698-98c4d01180a2" />
2. Download [Windows 11 Disk Image (ISO) for x64 devices](https://www.microsoft.com/en-us/software-download/windows11)  
   <img width="1889" height="974" alt="Windows 11 Disk Image ISO" src="https://github.com/user-attachments/assets/6c5054b3-321e-46db-b209-952ca18a9175" />
3. Download [Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022)  
   <img width="1897" height="984" alt="Windows Server 2022" src="https://github.com/user-attachments/assets/fc97518e-93d7-495a-b208-e3278c990b6d" />

---

## Creating Server and Windows 11 Virtual Machines

### [Creating Windows 11 VM](https://www.youtube.com/watch?v=TC888vEySK8&list=PLBE9zIgxYPms&index=3)

1. Download Windows 11.
2. Create a new virtual machine named `Windows 11`.
3. Set the ISO image to `windows 11_client_x64`.
4. Set up a password and confirm.
5. Allocate 6,000 MB RAM and 4 CPUs, then click finish.
6. Configure Windows 11; once completed, click **Devices** and select **Insert Guest Additions CD image** (this maps the CD drive).
7. Navigate to `File Explorer -> CD Drive -> VBoxWindowsAdditions-amd64` and complete the installation.

---

### [Downloading & Configuring Windows Server](https://youtu.be/nOgvNllLhaw?si=qG5wJ6OUZQH7qTtV)

1. Download Windows Server 2022.
2. Create a server virtual machine in VirtualBox.
3. Name it `WindowsServer`.
4. Set the ISO image to the Server Evaluation ISO.
5. Uncheck "Proceed with unattended installation".
6. Allocate 10,000 MB RAM and 3 CPUs.
7. Check "Enable EFI".
8. Press `Input -> Keyboard -> Insert Ctrl+Alt+Delete` to log in.
9. Navigate to `Local Server -> Computer Name -> Change`.
10. Change the server name to `DC01` (Domain Controller 1).
11. Shut down the VM and open the settings for both `WindowsServer` and `Windows 11`. Under **Network**, configure:
    - **Adapter 1**: Host-only Adapter
    - **Adapter 2**: NAT

---

### [Configure IP Address & Subnet](https://youtu.be/vDGz11vpYpI?si=sqld2V2Mdi-ZD45M)

1. Inside Oracle VirtualBox Manager, navigate to `File -> Tools -> Network -> DHCP Server`.
2. Select an IP address lower than the lower bound (must be out of the DHCP scope).  
   *Example: Change `192.168.56.101` to `192.168.56.10`.*

---

## Set Server to Static IP Address

1. In Windows Server, open **View Network Connections**.
2. Right-click **Ethernet** -> select **Properties** -> select **Internet Protocol Version 4 (TCP/IPv4)**.
3. Click **Properties** -> select **Use the following IP address** and enter the new static IP address.
4. If an error dialog populates, input the last two octets and edit the second-to-last octet as needed.
5. Set the Subnet Mask to `255.255.255.0`.
6. Set the Preferred DNS Server to match your newly assigned static IP address.
7. Open **Command Prompt** (CMD) and run `ipconfig` to verify the IP address matches.
8. In Server Manager, go to `Add Roles and Features -> Next -> Next -> Active Directory Domain Services -> Next -> Next -> Install`.
9. In Server Manager, click the **Notification Warning** flag at the top -> select **Promote this server to a domain controller**.
10. Select **Add a new forest**, set the **Root domain name** to `LAB.local`, and click **Next**.
11. Enter and confirm the Directory Services Restore Mode (DSRM) password (`@@Ss608457`), click **Next** through default prompts, and click **Install** (the server will automatically reboot).

---

## Opening Active Directory and Creating Users & Groups

1. In Server Manager, go to `Tools -> Active Directory Users and Computers`.
2. Start and boot the Windows 11 VM.
3. In Windows Server, open **Active Directory Users and Computers** via the Start Menu or Server Manager.
4. Right-click `LAB.local` -> select `New -> Organizational Unit` -> name it `Accounts`.
5. Right-click `LAB.local` -> select `New -> Organizational Unit` -> name it `Groups`.
6. Under `Accounts`, right-click -> select `New -> User`. Enter the name (`Jim Watkins`) and User Logon Name (`jWatkins`).
7. Click **Next**, set the password (`##Ss608457`), and click **Finish**.
8. Create an additional test user as desired.
9. Open user properties and confirm membership in the `Domain Users` group.
10. Define Departmental Groups: `Finance`, `HR`, `Comm`, `Medical`, and `IT`.
11. Right-click `Groups` -> select `New -> Group` -> name it `Finance` (repeat for each group).
12. On the Windows 11 client, open CMD and execute `sysdm.cpl` (System Properties shortcut).
13. In CMD, execute `ncpa.cpl` (Network Connections shortcut).
14. Right-click **Ethernet** -> select **Properties** -> select **Internet Protocol Version 4 (TCP/IPv4)**.
15. Select **Use the following DNS server addresses**, point to the Domain Controller static IP address, and save changes.
16. In the VirtualBox toolbar, navigate to `Devices -> Network` and uncheck both Adapter 1 and Adapter 2.
17. Open `Settings -> System -> Activation -> Change product key` and enter the generic Windows Pro key: `VK7JG-NPHTM-C97JM-9MPGT-3V66T`.
18. Reconnect both Network Adapter 1 and Network Adapter 2.
19. In **System Properties**, click **Change**, select **Domain**, enter `LAB.local`, and authenticate using domain administrator credentials (`Administrator`).
20. Confirm the "Welcome to the LAB.local domain" message.
21. Restart the Windows 11 virtual machine.
22. In Active Directory Users and Computers under **Computers**, verify that the workstation object was successfully added.

---

## Signing In New Domain Users

1. Sign in to the Windows 11 VM using the newly provisioned user account (`pat johnson`).
2. Verify that the logon prompt specifies "Sign in to: LAB".
3. In Active Directory Users and Computers, select the user account to confirm the exact User Logon Name.
4. Set or update the account password as required.

---

## Adding Users to Security Groups

1. Double-click the target user -> select the **Member Of** tab -> click **Add**.
2. Enter the group name, click **Check Names**, and click **OK** / **Apply**.
3. Verify membership by opening the group properties and checking the **Members** tab.

---

## Configuring Folder Permissions for Groups (RBAC)

1. On the server, open **File Explorer**, navigate to the `C:` drive, and create a root directory named `Shared`.
2. Inside `Shared`, create dedicated folders for individual departments (e.g., `HR`, `Comms`, `Finance`).
3. Inside each departmental folder, create relevant subfolders (e.g., `HR Forms`, `Resumes`).
4. Configure Share Permissions:
   - Right-click the folder (`HR`) -> select **Properties** -> **Sharing** tab -> **Advanced Sharing**.
   - Check **Share this folder**, set the share name (`HR`), click **Permissions**, and grant `Full Control`, `Change`, and `Read`. Click **Apply** and **OK**.
5. Configure NTFS / Security Permissions:
   - Navigate to the **Security** tab -> click **Edit** -> click **Add**.
   - Type the departmental group (`HR`), click **Check Names**, and click **OK**.
   - Under permissions for `HR`, check **Modify**, **Read & execute**, **List folder contents**, **Read**, and **Write**. Click **Apply** and **OK**.

---

## Mapping Network Drives for Domain Users

1. On the client workstation, open **File Explorer**, right-click **Network**, and select **Map Network Drive**.
2. Enter the UNC path (`\\LAB.LOCAL\HR`) and select **Finish** to verify persistent drive access.
