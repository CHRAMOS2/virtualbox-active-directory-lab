# Active Directory Lab: Domain Architecture, Configuration & Access Control

## Overview
This project demonstrates the design, deployment, and configuration of an on-premises Active Directory Domain Services (AD DS) environment using Oracle VirtualBox. It covers configuring a Windows Server 2022 Domain Controller (`DC01`) for the domain `LAB.local`, establishing static IP and DNS networking, deploying a Windows 11 enterprise workstation, joining client machines to the domain, implementing Organizational Units (OUs), managing users and departmental security groups, and enforcing Role-Based Access Control (RBAC) via network share permissions and mapped network drives.

---

### Download the Following Files

1. Download [Oracle VirtualBox and Extension Pack](https://www.virtualbox.org/wiki/Downloads)  
   <img width="1892" height="979" alt="Oracle VirtualBox and Extension Pack" src="https://github.com/user-attachments/assets/82f6dbdf-c636-4b1e-9698-98c4d01180a2" />
2. Download [Windows 11 Disk Image (ISO) for x64 devices](https://www.microsoft.com/en-us/software-download/windows11)  
   <img width="1889" height="974" alt="Windows 11 Disk Image ISO" src="https://github.com/user-attachments/assets/6c5054b3-321e-46db-b209-952ca18a9175" />
3. Download [Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022)  
   <img width="1897" height="984" alt="Windows Server 2022" src="https://github.com/user-attachments/assets/fc97518e-93d7-495a-b208-e3278c990b6d" />

---

## Creating Server and Windows 11 Virtual Machines

### Creating Windows 11 VM

1. Download Windows 11.
2. Create a new virtual machine named `Windows 11`.
3. Set the ISO image to `windows 11_client_x64`.
4. Set up a password and confirm.
5. Allocate 6,000 MB RAM and 4 CPUs, then click finish.
6. Configure Windows 11; once completed, click **Devices** and select **Insert Guest Additions CD image** (this maps the CD drive).
7. Navigate to `File Explorer -> CD Drive -> VBoxWindowsAdditions-amd64` and complete the installation.

---

### Downloading & Configuring Windows Server

1. Download Windows Server 2022.
2. Create a server virtual machine in VirtualBox.
3. Name it `WindowsServer`.
4. Set the ISO image to the `SERVER_EVAL_x64FRE_en-us`.
5. Uncheck "Proceed with unattended installation".
6. Allocate 10,000 MB RAM and 3 CPUs.
7. Check "Enable EFI".
8. Open WindowsServer in `Windows Server 2022 Standard Evaluation Desktop Experience x64`
9. Press `Input -> Keyboard -> Insert Ctrl+Alt+Delete` to log in.
10. Navigate to `Local Server -> Computer Name -> Change`.
11. Change the server name to `DC01` (Domain Controller 1).
12. Shut down the VM and open the settings for both `WindowsServer` and `Windows 11`. Under **Network**, configure:
    - **Adapter 1**: Host-only Adapter
    - **Adapter 2**: NAT

---

### Configure IP Address & Subnet

1. Inside Oracle VirtualBox Manager, navigate to `File -> Tools -> Network -> DHCP Server`. 
2. Select an IP address lower than the lower bound (must be out of the DHCP scope).  
   *Example: Change `192.168.56.101` to `192.168.56.10`.* <img width="1913" height="1026" alt="image" src="https://github.com/user-attachments/assets/98ae325f-19a9-4bcd-933f-9375f199d207" />


---

## Set Server to Static IP Address

1. In Windows Server, open **View Network Connections** or `ncpa.cpl` in CMD.
2. Right-click **Ethernet** -> select **Properties** -> select **Internet Protocol Version 4 (TCP/IPv4)**.
3. Click **Properties** -> select **Use the following IP address** and enter the new static IP address.
4. If an error dialog populates, input the last two octets and edit the second-to-last octet as needed.
5. Set the Subnet Mask to `255.255.255.0`.
6. Set the Preferred DNS Server to match your newly assigned static IP address.
7. Open **Command Prompt** (CMD) and run `ipconfig` to verify the IP address matches.

## Install Active Directory

1. In Server Manager, go to `Dashboard -> Add Roles and Features -> Next -> Next -> Active Directory Domain Services -> Next -> Next -> Install`.
2. In Server Manager, click the **Notification Warning** flag at the top -> select **Promote this server to a domain controller**.
3. Select **Add a new forest**, set the **Root domain name** to `LAB.local`, and click **Next**.
4. Enter and confirm the Directory Services Restore Mode (DSRM) password, click **Next** through default prompts, and click **Install** (the server will automatically reboot).


---

## Opening Active Directory and Creating Organization Units (folder)

1. In Server Manager, go to `Tools -> Active Directory Users and Computers`.
2. Start and boot the Windows 11 VM.
3. In Windows Server, open **Active Directory Users and Computers** via the Start Menu or Server Manager.
4. Right-click `LAB.local` -> select `New -> Organizational Unit` -> name it `Accounts`.
5. Right-click `LAB.local` -> select `New -> Organizational Unit` -> name it `Groups`.


---

## Creating New Accounts (New Users)

1. Under `Accounts`, right-click -> select `New -> User`. Enter the name (`Jim Watkins`) and User Logon Name (`jWatkins`).
2. Click **Next**, set a password, and click **Finish**.
3. Create additional test user as desired.
4. Open user properties and confirm membership in the `Domain Users` group.


---

## Creating New Groups (Departments)

1. Define Departmental Groups: `Finance`, `HR`, `Comm`, `Medical`, and `IT`.
2. Right-click `Groups` -> select `New -> Group` -> name it `Finance` (repeat for each group).


---

## Joining Domain in Windows 11

1. Open Windows 11 client.
2. In CMD, execute `ncpa.cpl` (Network Connections shortcut).
3. Right-click **Ethernet** -> select **Properties** -> select **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Use the following DNS server addresses**, point to the Domain Controller static IP address, and save changes. <img width="565" height="456" alt="image" src="https://github.com/user-attachments/assets/6c0d8989-ebe4-4a2d-acd9-3e6d2a84421f" />



---

## Windows Pro Activation & Domain Join

1. In the VirtualBox toolbar, navigate to `Devices -> Network` and uncheck both Adapter 1 and Adapter 2.
2. Open `Settings -> System -> Activation -> Change product key` and enter the generic Windows Pro key: `VK7JG-NPHTM-C97JM-9MPGT-3V66T`.
3. Reconnect both Network Adapter 1 and Network Adapter 2.
4. In CMD, execute `sysdm.cpl` (System Properties)
5. In **System Properties**, click **Change**, select **Domain**, enter `LAB.local`, and authenticate using domain administrator credentials (`Administrator`).
6. Confirm the "Welcome to the LAB.local domain" message.
7. Restart the Windows 11 virtual machine.
8. In Active Directory Users and Computers under **Computers**, verify that the workstation object was successfully added.

---

## Signing In New Domain Users

1. Sign in to the Windows 11 VM using the newly provisioned user account (`jim watkins`).
2. Verify that the logon prompt specifies `Sign in to: LAB"`
3. In Windows Server, Open `Active Directory Users and Computers`, select the user account to confirm the exact User Logon Name.
4. Set or update the account password as required.

---

## Adding Users to Security Groups

1. Double-click the target user -> select the **Member Of** tab -> click **Add**.
2. Enter the group name, click **Check Names**, and click **OK** / **Apply**.
3. Verify membership by opening the group properties and checking the **Members** tab.

---

## Configuring Folder Permissions for Groups (RBAC)

1. On the Windows Server, open **File Explorer**, navigate to the `Local Disk (C:)` drive, and create a folder named `Shared`.
2. Inside `Shared`, create dedicated folders for individual departments (e.g., `HR`, `Comms`, `Finance`). <img width="1208" height="815" alt="image" src="https://github.com/user-attachments/assets/86da1074-9427-404d-ac64-41bec09e52a7" />

3. Inside each departmental folder, create relevant subfolders (e.g., `HR Forms`, `Resumes`). <img width="1360" height="860" alt="image" src="https://github.com/user-attachments/assets/1ca0f308-e0f9-4549-9aee-2c5b2da8a2ae" />

4. Configure Share Permissions:
   - Right-click the folder (`HR`) -> select **Properties** -> **Sharing** tab -> **Advanced Sharing**.
   - Check **Share this folder**, set the share name (`HR`), click **Permissions**, and grant `Full Control`, `Change`, and `Read`. Click **Apply** and **OK**. <img width="1360" height="860" alt="image" src="https://github.com/user-attachments/assets/1ee2e77c-d4fd-4af5-92e1-a2af6dc4fefd" />

5. Configure NTFS / Security Permissions:
   - Navigate to the **Security** tab -> click **Edit** -> click **Add**.
   - Type the departmental group (`HR`), click **Check Names**, and click **OK**. <img width="1186" height="848" alt="image" src="https://github.com/user-attachments/assets/91574c05-72a7-4175-a98b-31f60488f416" />

   - Under permissions for `HR`, check **Modify**, **Read & execute**, **List folder contents**, **Read**, and **Write**. Click **Apply** and **OK**. <img width="516" height="545" alt="image" src="https://github.com/user-attachments/assets/fbc493e8-978d-4a45-9506-a1572ebd3a48" />


---

## Temp Users (Interns / Contract Employees)
1. `User Properties -> Account -> Account Expires` <img width="593" height="691" alt="image" src="https://github.com/user-attachments/assets/4b4c320c-69b5-41e7-9d8d-6617601b8829" />

--- 

## Mapping Network Drives for Domain Users

1. On Windows 11, open **File Explorer**, right-click **Network**, and select **Map Network Drive**. <img width="1236" height="682" alt="image" src="https://github.com/user-attachments/assets/38cac9b0-1a12-4a3b-8685-384027d296a4" />

2. In the blank box Folder: Enter `\\LAB.LOCAL\HR` and select **Finish** to verify drive access.
