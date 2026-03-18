# 🚀 Azure Firewall Manager + Virtual WAN Lab

This project demonstrates how to deploy and configure a **Secured Virtual Hub using Azure Firewall Manager** within an Azure Virtual WAN architecture.

---

## 📋 Lab Overview

In this lab, I implemented a secure hub-and-spoke network architecture using:

* Azure Virtual WAN
* Secured Virtual Hub
* Azure Firewall (Standard SKU)
* Firewall Policy
* Hub-Spoke topology
* Workload Virtual Machines

---

## 🏗️ Architecture

* 1 Virtual WAN: `Vwan-01`
* 1 Secured Virtual Hub: `Hub-01`
* Azure Firewall deployed in the hub
* 2 Spoke VNets:

  * `Spoke-01`
  * `Spoke-02`
* 2 Virtual Machines:

  * `Srv-workload-01`
  * `Srv-workload-02`

---

## 🔐 Security Configuration

* Internet traffic → **Secured via Azure Firewall**
* Private traffic → **Forced through Azure Firewall**
* Inter-hub traffic → **Disabled**
* All connections secured using **Firewall Policy**

---

## 🖼️ Screenshots

### 🔹 Azure Firewall Security Configuration
[![Azure Firewall](azure-firewall-security-configuration.PNG)](./azure-firewall-security-configuration.PNG)

### 🔹 Azure Resources Overview
[![Resources](azure-resource-manager-overview.PNG)](./azure-resource-manager-overview.PNG)

### 🔹 Virtual Machine RDP Access
[![RDP](azure-vm-rdp-connection.PNG)](./azure-vm-rdp-connection.PNG)

---

## ⚙️ Deployment (ARM Templates)

### Step 1 — Deploy Backend Virtual Machines

```powershell
$RGName = "fw-manager-rg"

New-AzResourceGroupDeployment `
  -ResourceGroupName $RGName `
  -TemplateFile centralindia-firewallmanager.json `
  -TemplateParameterFile centralindia-firewallmanager.parameters.json
```

---

## 📁 ARM Templates

- 🔹 [Deployment Template](./centralindia-firewallmanager.json)  
- 🔹 [Parameters File](./centralindia-firewallmanager.parameters.json)  
---

## 💡 Key Learnings

* Deploying a **Secured Virtual Hub** using Azure Firewall Manager
* Understanding **traffic flow (Internet vs Private)**
* Centralized security with **Azure Firewall**
* Applying **Firewall Policies across hub connections**
* Designing a **secure hub-and-spoke architecture**

---

## 🔗 Author

👨‍💻 Mina Gaballa
