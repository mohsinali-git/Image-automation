# 🚀 Azure Virtual Desktop — Image Automation Pipeline

> **Automate Once. Upgrade Forever.**
> Windows 11 image upgrade from 23H2 → 24H2 with zero manual steps.

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Windows11](https://img.shields.io/badge/Windows_11-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![AVD](https://img.shields.io/badge/AVD-Specialist-blue?style=for-the-badge)

---

## 📸 Architecture Overview

![AVD Image Automation](Image_automation_terrafrom.png)

---

## ⚡ What This Does

```
Change 3 values in terraform.tfvars
            ↓
Stage A — Build new image (~45 mins)
  ✅ Fresh Windows 11 24H2 VM created
  ✅ Chrome + Notepad++ installed (no RDP!)
  ✅ Sysprep runs automatically
  ✅ Golden image captured → gallery 2.0.0
            ↓
Stage B — Deploy new session hosts (~10 mins)
  ✅ Old 23H2 hosts destroyed
  ✅ New hosts from gallery 2.0.0
  ✅ Registered to host pool automatically
  ✅ Windows 24H2 verified
```

**Total manual steps: ZERO**
**RDP sessions needed: NEVER**

---

## 🔄 How Simple Is the Upgrade?

```hcl
# terraform.tfvars — only 3 values change

build_image_sku      = "win11-24h2-avd"   # ← was win11-23h2-avd
image_version        = "2.0.0"            # ← was 1.0.0
enable_session_hosts = false              # ← toggle to true after build
```

**That's it. Nothing else changes.**

---

## 📁 Module Structure — 10 Reusable Modules

```mermaid
graph LR
    ROOT["🗂️ modules/"]

    ROOT --> RG["1️⃣ resourcegroup/\nResource Group"]
    ROOT --> NET["2️⃣ network/\nVNet + Subnet"]
    ROOT --> STR["3️⃣ storage/\nScript Storage"]
    ROOT --> GAL["4️⃣ image-gallery/\nCompute Gallery"]
    ROOT --> BVM["5️⃣ build-vm/\nBuild VM"]
    ROOT --> APP["6️⃣ app-install/\nChrome + Notepad++"]
    ROOT --> SYS["7️⃣ sysprep/\nAuto Generalize"]
    ROOT --> CAP["8️⃣ image-capture/\nCapture to Gallery"]
    ROOT --> HP["9️⃣ hostpool/\nAVD Host Pool"]
    ROOT --> SH["🔟 session-hosts/\nDeploy from Gallery"]
```

| # | Module | Purpose | Key Resource |
|---|--------|---------|--------------|
| 1 | `resourcegroup/` | Creates resource group | `azurerm_resource_group` |
| 2 | `network/` | VNet + subnet | `azurerm_virtual_network` |
| 3 | `storage/` | Uploads install scripts | `azurerm_storage_blob` |
| 4 | `image-gallery/` | Gallery + image definition | `azurerm_shared_image_gallery` |
| 5 | `build-vm/` | Windows 11 build VM | `azurerm_windows_virtual_machine` |
| 6 | `app-install/` | Chrome + Notepad++ via CSE | `azurerm_virtual_machine_extension` |
| 7 | `sysprep/` | Auto generalize + shutdown | `azurerm_virtual_machine_run_command` |
| 8 | `image-capture/` | Capture to gallery | `null_resource + az CLI` |
| 9 | `hostpool/` | AVD Host Pool + Workspace | `azurerm_virtual_desktop_host_pool` |
| 10 | `session-hosts/` | Deploy from gallery | `azurerm_windows_virtual_machine` |

---

## 🏗️ Pipeline Flow

```mermaid
graph TD
    A["🖥️ Build VM\nwin11-24h2-avd"] --> B["📦 App Install\nChrome + Notepad++\nNo RDP needed!"]
    B --> C["⚙️ Sysprep\n/generalize /oobe\n/shutdown /quiet"]
    C --> D["📸 Image Capture\nGallery version 2.0.0\nProvisioningState: Succeeded"]
    D --> E["🖥️ Session Hosts\nDeploy from 2.0.0\nAVD Agent registered"]
    E --> F["✅ Verified\nDisplayVersion: 24H2\nCurrentBuild: 26100"]
```

---

## 📊 Before vs After

| | Before | After |
|---|---|---|
| **Windows Version** | 23H2 | 24H2 ✅ |
| **Build Number** | 22631 | 26100 ✅ |
| **Gallery Version** | 1.0.0 | 2.0.0 ✅ |
| **Manual Steps** | 0 | 0 ✅ |
| **RDP Sessions** | 0 | 0 ✅ |

---

## 💰 Cost Optimization

| Resource | Status | Cost |
|---|---|---|
| Build VM | Deallocates after capture | ~$2 (2hrs only) |
| Session Hosts | Running during use | ~$70/mo each |
| Storage | Always on | ~$5/mo |
| **Destroy after demo** | **Everything gone** | **~$5-10 total** |

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/Shabeer1024/avd-image-automation

# 2. Navigate to image automation
cd avd-Image-automation

# 3. Copy variables
cp terraform.tfvars.example terraform.tfvars
# Fill in your values

# 4. Initialize
terraform init

# 5. Stage A — Build image
terraform plan \
  -replace="module.build_vm.azurerm_windows_virtual_machine.AVD-VM" \
  -replace="module.build_vm.azurerm_network_interface.AVD-interface" \
  -out main.tfplan
terraform apply main.tfplan

# 6. Stage B — Deploy session hosts
# Update enable_session_hosts = true in terraform.tfvars
terraform plan \
  -replace="module.session_hosts.azurerm_windows_virtual_machine.session_host[0]" \
  -out main.tfplan
terraform apply main.tfplan
```

---

## ✅ Validate the Upgrade

```powershell
# Check Windows version on session host
az vm run-command invoke `
  --resource-group AVD-Image-Lab `
  --name avd-sh-0 `
  --command-id RunPowerShellScript `
  --scripts "Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object DisplayVersion, CurrentBuild"

# Check gallery versions
az sig image-version list `
  --resource-group AVD-Image-Lab `
  --gallery-name avdLabGallery `
  --gallery-image-definition avd-win11-multisession `
  --query "[].{Version:name, State:provisioningState}" `
  -o table
```

---

## 🧹 Clean Destroy

```powershell
# Delete gallery versions first
az sig image-version delete --gallery-image-version 1.0.0 ...
az sig image-version delete --gallery-image-version 2.0.0 ...

# Remove stuck state
terraform state rm module.sysprep.azurerm_virtual_machine_run_command.sysprep
terraform state rm module.app_install.azurerm_virtual_machine_extension.app_install

# Destroy everything
terraform destroy
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Terraform** | Infrastructure as Code |
| **Azure Virtual Desktop** | Desktop virtualization |
| **Azure Compute Gallery** | Image versioning |
| **Windows 11 24H2** | Session host OS |
| **CustomScriptExtension** | Silent app install |
| **Azure CLI** | Image capture |
| **PowerShell** | Automation scripts |

---


---

## 🔗 Related Projects

- 🏗️ [AVD Infrastructure Automation](https://github.com/Shabeer1024/azure-avd-infra-automation) — Full enterprise AVD with Domain Controller, FSLogix, Monitoring and Auto Scaling

---

## 👤 Author

**Shabeer Shukoor**
Azure Cloud Enthusiast ☁️ | CloudOps  | Exploring Azure Administration | AVD Specialist | AZ-700 | AZ-140 | Terraform | Azure Networking | Modern Workspace | ITIL V4

- GitHub: [@Shabeer1024](https://github.com/Shabeer1024/avd-image-automation.git)
- LinkedIn: [Shabeer Shukoor](https://www.linkedin.com/in/shabeer-s-82690a156/)

---

## ⭐ Star This Repo

If this helped you — please star the repo!
It helps others discover this project 🙏

---

*Automate Once. Upgrade Forever.* 🚀# avd-image-automation-main
