---
permalink: /projects/
title: "Projects"
---

Here are some of the cloud, network, and cybersecurity projects I have worked on:

### 1. Kali Linux Security Lab
* **Overview:** Pre-built Kali Linux virtual machine environment configured for penetration testing and vulnerability assessments.
* **GitHub Link:** [View on GitHub](https://github.com)

---

### 2. Securing Azure SQL Database with Azure Key Vault (Always Encrypted)
* **Overview:** Deployed a secure cloud database architecture in Microsoft Azure using Infrastructure-as-Code (ARM templates) and implemented column-level data encryption backed by Azure Key Vault.
* **Architecture & Key Tasks:**
  * **Infrastructure Deployment:** Provisioned an Azure Virtual Machine (with Visual Studio & SSMS) and an Azure SQL Database using an ARM template.
  * **Key Vault Configuration:** Created an Azure Key Vault, generated a Column Master Key (CMK), and stored database credentials securely as Key Vault secrets.
  * **Access Control & Identity:** Configured Azure SQL firewall rules and Key Vault access policies to grant least-privilege cryptographic access to the client application.
  * **Database Encryption & Validation:** Configured **Always Encrypted** on sensitive SQL table columns via SSMS and validated end-to-end encrypted data retrieval through a .NET data-driven application.
* **Technologies:** Microsoft Azure, Azure Key Vault, Azure SQL Database, ARM Templates, Always Encrypted, SSMS
