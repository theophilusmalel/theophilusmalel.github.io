---
permalink: /projects/
title: "Projects"
---

A collection of hands-on cloud security, network architecture, and cybersecurity lab deployments I have designed and implemented across Microsoft Azure and Linux environments.

---

### 1. Securing Azure SQL Database with Azure Key Vault (Always Encrypted)
* **Overview:** Deployed a secure cloud database architecture in Microsoft Azure using Infrastructure-as-Code (ARM templates) and implemented column-level data encryption backed by Azure Key Vault.
* **Key Implementations:**
  * **Infrastructure Deployment:** Provisioned an Azure Virtual Machine (with Visual Studio & SSMS) and an Azure SQL Database using an ARM template (`arm-exercise-rg`).
  * **Key Vault Configuration:** Created an Azure Key Vault, generated a Column Master Key (CMK), and stored database credentials securely as Key Vault secrets.
  * **Access Control & Identity:** Configured Azure SQL firewall rules and Key Vault access policies to grant least-privilege cryptographic access to the client application.
  * **Database Encryption & Validation:** Configured **Always Encrypted** on sensitive SQL table columns via SSMS and validated end-to-end encrypted data retrieval through a .NET data-driven application.
* **Technologies:** Microsoft Azure, Azure Key Vault, Azure SQL Database, ARM Templates, Always Encrypted, SSMS

---

### 2. Azure Network Virtual Appliance (NVA) Custom Routing & VM Backup
* **Overview:** Architected a segmented Azure Virtual Network (`publicnet`) using a Network Virtual Appliance (`NVA`) to inspect and route traffic between public and private virtual machines, paired with automated disaster recovery.
* **Key Implementations:**
  * **Segmented Compute & Networking:** Deployed `PublicVM`, `PrivateVM`, and a dedicated `NVA` virtual machine with isolated Network Interfaces and Public IPs (`routing` resource group).
  * **Custom Routing & Perimeter Security:** Configured User-Defined Routes (UDRs) via an Azure Route Table (`publictable`) and granular Network Security Groups (`PublicVM-nsg`, `NVA-nsg`) to enforce traffic inspection through the NVA.
  * **Backup & Business Continuity:** Provisioned an Azure Recovery Services Vault (`vault714`) to manage virtual machine backup and recovery policies.
* **Technologies:** Microsoft Azure, Azure Route Tables (UDRs), Network Virtual Appliance (NVA), Network Security Groups (NSGs), Recovery Services Vault

---

### 3. Azure Zero-Trust Micro-Segmentation with Application Security Groups (ASGs)
* **Overview:** Designed role-based network micro-segmentation in Azure to isolate multi-tier web and application workloads without relying on static IP rules.
* **Key Implementations:**
  * **Workload Grouping:** Configured dedicated Application Security Groups (`ASG-WebServers` and `ASG-AppServers`) to logically group compute tiers (`NSG` resource group).
  * **East-West Traffic Filtering:** Enforced least-privilege firewall policies using a centralized Network Security Group (`BuffaloNSG1`) governing traffic flow between web and application tiers.
* **Technologies:** Microsoft Azure, Application Security Groups (ASGs), Network Security Groups (NSGs), Zero-Trust Segmentation

---

### 4. Enterprise Azure Hub-and-Spoke Network & Hybrid DNS Architecture
* **Overview:** Built a scalable multi-VNet hub-and-spoke network topology combined with public and private Azure DNS zones for enterprise internal and external name resolution.
* **Key Implementations:**
  * **Hub-and-Spoke Topology:** Provisioned `hub-vnet`, `app-vnet`, and `CoreServicesVnet` (`RG1` & `az104-rg4`) to centralize shared services and isolate application environments.
  * **Public & Private DNS Management:** Configured public Azure DNS zones (`buffalotechnologies.com`, `buffalatech.com`) alongside a Private DNS zone (`://buffalotech.com`) for split-horizon internal name resolution.
* **Technologies:** Microsoft Azure, Virtual Networks, Hub-and-Spoke Architecture, Azure DNS, Private DNS Zones

---

### 5. Azure Global Traffic Manager, Containers & Static Web Hosting
* **Overview:** Deployed high-availability cloud workloads utilizing DNS-based global traffic routing, containerized microservices, and Azure Storage web hosting.
* **Key Implementations:**
  * **Global Load Balancing & Routing:** Configured an Azure Traffic Manager profile (`buffalosavannah-tm`) to manage endpoint health and global traffic distribution.
  * **Containers & Compute:** Deployed containerized applications via Azure Container Instances (`az104-c1`), hardened Linux virtual machines (`test-ubuntu-cus-vm-nsg`), and private virtual networks (`private-LAN`, `vnet-southafricanorth-1`).
  * **Storage & Telemetry:** Hosted web assets using Azure Storage (`apublicwebsite`) and integrated Network Watcher and Log Analytics Workspaces for centralized network diagnostics and log monitoring.
* **Technologies:** Microsoft Azure, Azure Traffic Manager, Azure Container Instances, Azure Storage, Network Watcher, Log Analytics

---

### 6. Automated Kali Linux Security Lab Environment
* **Overview:** Built a repeatable, pre-configured Kali Linux virtual machine setup to streamline penetration testing, packet analysis, and vulnerability assessments.
* **GitHub Repository:** [View on GitHub](https://github.com)
