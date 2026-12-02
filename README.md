# Infrastructure of Small Business — System Administration Capstone

End-to-end 8-layer production IT infrastructure built hands-on across **3 physical rack servers** and an enterprise network switch (**120-Hour System Administration Diploma** at *Portegy IT Solutions*).

![Architecture Blueprint](images/Post4_04_Small_Business_Infra_Blueprint.png)

---

## Project Scope & Architecture (8 Layers)

1. **Physical Rack Servers & Bare-Metal Setup (HP ProLiant DL360 / DL380p Gen8 & Dell)**
   - Hardware RAID configuration, OS installation, and initial system hardening.
2. **Virtualization (VMware ESXi 7 & vCenter)**
   - VMFS datastores, virtual switches (LAN/WAN), and multi-server VM provisioning.
3. **Active Directory Domain Services (Windows Server 2019)**
   - Domain Controller deployment, OU hierarchy, user/group management, and domain join operations.
4. **Group Policy Objects (GPO), FSRM & FTP**
   - Security policies, user restrictions, File Server Resource Manager quotas/screening, and FileZilla FTP service.
5. **Core Network & Application Services (DNS, DHCP, WDS, IIS & RDS)**
   - IP addressing, DHCP scopes, PXE remote OS deployment (WDS), IIS web hosting, and Remote Desktop Services.
6. **Backup & Disaster Recovery (Veeam Backup & Replication v12)**
   - VMware CBT snapshot backups, full VM restore, and file-level recovery.
7. **Perimeter Security & Routing (FortiGate Firewall)**
   - Firewall policies, NAT, VLAN segmentation, and SSL / Site-to-Site VPN.
8. **Network Security & Web Filtering (Sophos XG Firewall)**
   - Security policies, web filtering, and VPN configuration.

---

## Hands-On Rack & Lab Gallery

| Physical Rack Servers | ESXi DCUI Console |
|---|---|
| ![Rack Servers](images/Post1_01_3_Rack_Servers_And_ESXi_Host.jpeg) | ![ESXi Console](images/Post1_02_ESXi_DCUI_Console_Rack_Server.jpeg) |

| Whiteboard Architecture & FTP Lab | Veeam Backup & DR Lab |
|---|---|
| ![Whiteboard](images/Post2_02_Whiteboard_Architecture_And_FTP_Lab.jpeg) | ![Veeam DR](images/Post3_02_Veeam_Backup_ESXi_Lab_Screenshot.png) |

| Switch Cabling | Team Deployment |
|---|---|
| ![Switch Cabling](images/Post3_01_Switch_Cabling_Physical_Network.jpeg) | ![Team Photo](images/Post4_01_Final_Project_Team_Photo.jpeg) |

---

## Certificate of Achievement

![Certificate of Achievement](images/Post4_02_Certificate_Project_Achievement.jpg)

---

**Author:** ENG. Omar Salah El-Din Mohamed
