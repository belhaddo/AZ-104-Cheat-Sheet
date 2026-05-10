# ☁️ AZ-104: Microsoft Azure Administrator — Ultimate Cheat Sheet (2026)

> **Identity Update:** As of 2026, all exam questions use **Microsoft Entra ID** (formerly Azure AD).

---

## 📋 Table of Contents

1. [Exam Trap Vocabulary](#1-exam-trap-vocabulary)
2. [Identity & Governance](#2-identity--governance)
3. [Infrastructure as Code (ARM Templates)](#3-infrastructure-as-code-arm-templates)
4. [Command Line, PowerShell & CLI](#4-command-line-powershell--cli)
5. [Networking](#5-networking)
6. [Storage & Data](#6-storage--data)
7. [Compute & Availability](#7-compute--availability)
8. [Kubernetes (AKS) Scaling & Storage](#8-kubernetes-aks-scaling--storage)
9. [Agents & Vaults Matrix](#9-agents--vaults-matrix)
10. [Monitoring & Diagnostics](#10-monitoring--diagnostics)
11. [VPN Gateway Reference](#11-vpn-gateway-reference)
12. [DNS Record Types](#12-dns-record-types)
13. [Tool Comparison (Portal / CLI / PowerShell)](#13-tool-comparison)
14. [Numerical Cheat Sheet](#14-numerical-cheat-sheet)
15. [Final Exam Brain Dump](#15-final-exam-brain-dump)

---

## 1. Exam Trap Vocabulary

> Microsoft uses specific words to trick you. Memorize these direct translations.

| If the question says… | The answer is… | Why? |
|---|---|---|
| **"Move" a VM to a new Region** | **Azure Site Recovery (ASR)** | You cannot use the "Move" button to change regions — only Resource Groups/Subscriptions. |
| **Fix a glitchy VM on a bad host** | **Redeploy** | Moves the VM to a new physical server in the *same* region. |
| **Load balance VPN/On-Prem users** | **Internal Load Balancer** | VPN traffic is private. Public LBs require internet exit. |
| **Route traffic based on URL (`/images`)** | **Application Gateway** | Standard LBs are Layer 4 (IP/Port). App Gateway is Layer 7 (HTTP). |
| **Prevent accidental deletion** | **CanNotDelete Lock** | RBAC "Reader" doesn't stop an Owner from deleting. Locks stop everyone. |
| **Migrate 50 TB with slow internet** | **Azure Data Box** | Physical shipping is faster than the internet for massive data. |
| **"Immediate access" to cold data** | ❌ **Not Archive** | Archive requires 1–15 hr rehydration. Archive is a trap when "immediate" is mentioned. |
| **VM shows "Failed" state after update** | **Reapply** (not Redeploy) | Redeploy is too extreme for a simple state failure. |
| **On-prem needs to resolve Azure private DNS** | **Azure DNS Private Resolver** | Use Inbound Endpoint for on-prem → Azure; Outbound for Azure → on-prem. |

---

## 2. Identity & Governance

### RBAC vs. Azure Policy vs. Locks

| Tool | Controls | Use Case |
|---|---|---|
| **RBAC** | **WHO** can do something | "Bob can restart VMs" |
| **Azure Policy** | **WHAT** can exist | "Only VMs in Japan East are allowed" / "All VMs must have a tag" |
| **Locks** | **PREVENT** changes entirely | Stop accidental deletion or modification for everyone |

> **Lock Inheritance:** Locks inherit **downwards**. A `ReadOnly` lock on a Storage Account prevents listing Access Keys (listing keys is an API "write" action).

### RBAC Role Comparison (Least Privilege)

| Role | Key Capability | Use Case |
|---|---|---|
| **User Access Administrator** | Manage RBAC assignments | Granting access without full Owner power |
| **Resource Policy Contributor** | Manage Azure Policies | Compliance officers who don't manage VMs |
| **Contributor** | Full resource management | Managing VMs/Networks but cannot grant access |
| **Reader** | View only | Auditing without changes |
| **Storage Account Contributor** | Manage the storage shell | SKUs, tags, firewall rules — **NOT file data** |
| **Storage Blob Data Contributor** | Read/write blob data | Uploading files to containers — needs **"DATA"** in the name |

> ⚠️ **Data Plane Trap:** `Storage Account Contributor` cannot upload files. You need `Storage Blob Data Contributor`.

### The "Elevated Access" Trap

**Scenario:** You are a **Global Administrator** but cannot see or manage Azure Subscriptions.  
**Fix:** Go to **Entra ID → Properties** and toggle **"Access management for Azure resources"** to **Yes**. This assigns you the **User Access Administrator** role at the Root Management Group level.

### Entra ID — Source of Authority

| User Type | Edit Job Title/Department |
|---|---|
| Cloud-created users & Guests | Edit in **Azure** |
| Windows Server AD synced users | Edit **on-premises only** |
| **UsageLocation** | Can be edited for **everyone** in Azure (required for O365 licensing) |

### Administrative Units (AU)

> **Pitfall:** Scoping a role to a **Resource Group** gives access to *resources*. Scoping to an **Administrative Unit** gives access to a *subset of users/groups* (e.g., London HR users).

### Conditional Access — Report-Only Mode

**Scenario:** You want to see how a new MFA policy affects a group without blocking them yet.  
**Solution:** Set the policy to **Report-only** mode. Results appear in Sign-in logs; users are not challenged.

### SSPR Group Scope

| Identity Type | Can be selected for SSPR? |
|---|---|
| Security Group | ✅ Yes |
| M365 Group | ✅ Yes |
| Dynamic Group | ✅ Yes |
| Individual User | ❌ No — SSPR "Selected" blade only accepts group IDs |

### Tagging

- Tags are **not inherited** from Resource Groups to Resources by default.
- Use **Azure Policy** (Append/Inherit effect) to enforce tag inheritance.
- Max **50 tags** per resource.

### Tenant Move

> Moving a subscription to a new Entra ID tenant **deletes all RBAC assignments**.

---

## 3. Infrastructure as Code (ARM Templates)

You don't need to write JSON from scratch — just know how to read these key blocks:

| Property | What it does |
|---|---|
| **`dependsOn`** | Ensures a resource is deployed before another. A VM deploying with a VNet must `dependsOn` the VNet. Most tested JSON property. |
| **`copy` + `"count": 5`** | Deploys 5 identical resources in **parallel** (e.g., 5 Web Apps). |
| **`parameters`** | Inputs provided **at deployment time** (e.g., VM name). |
| **`variables`** | Static values calculated **inside** the template. |

---

## 4. Command Line, PowerShell & CLI

### PowerShell Verb Logic

| Goal | Verb |
|---|---|
| Create a new resource | `New-Az...` |
| Modify an existing resource | `Update-Az...` or `Set-Az...` |
| Add something to a resource | `Add-Az...` |

### CLI Structure

```
az <resource> <action>
```

Examples: `az vm create`, `az vm update`, `az network vnet create`

### The Identity Trap

| Task | Module |
|---|---|
| Manage Azure Resources (VMs, VNets) | **Az module** — `Get-AzVM` |
| Manage Entra Users/Groups | **MgGraph module** — `Get-MgUser`, `New-MgGroup` |

### Tool Decision Guide

| Scenario | Best Tool |
|---|---|
| "Minimize effort" + one-time task | **Azure Portal** |
| "Automate" + repeatable | **Azure CLI or PowerShell** |
| Bulk create 500 users | **PowerShell** (script) or **Portal** (Bulk CSV upload) |
| On-the-go / public computer | **Azure Cloud Shell** |
| Administrator uses a **Linux** machine | **Azure CLI** (not PowerShell) |

### Tool Comparison Table

| Feature | Portal | PowerShell | Azure CLI | Cloud Shell |
|---|---|---|---|---|
| Interface | GUI | Verb-Noun (`Get-AzVM`) | Command-Action (`az vm list`) | Browser terminal |
| Best for | Discovery & visualization | Complex/object-oriented logic | DevOps / cross-platform | Quick access without setup |
| Output | Visual dashboards | .NET Objects | JSON strings | Terminal text |

### Portal-Exclusive Features

- **Network Watcher Topology** — visual VNet map
- **Advisor Score** — full optimization graphs
- **"Check Access" tab** — view effective permissions per user

### Cloud Shell Extras

- Type `code .` to open a built-in **VS Code** editor in the browser
- Auto-mounts a **File Share** to persist your `$Home` directory

---

## 5. Networking

### VNet Peering

- **Not Transitive:** A peers to B, B peers to C → **A cannot talk to C**. Peer A to C directly.
- **Gateway Transit:** VNet A must select **"Use Remote Gateways"**; VNet B must select **"Allow Gateway Transit"**.
- **Overlap:** You cannot peer VNets with overlapping IP spaces.
- **After adding a new IP range:** Click **Sync** on the peering link (hitless — no traffic drop).

#### When to Sync vs. Delete/Recreate

| Use "Sync" when… | Delete & Recreate when… |
|---|---|
| Adding/expanding/removing an address range | IP address overlap exists |
| Exam says "minimize effort" | Changing from Policy-based to Route-based gateway |
| — | Resizing from **Basic SKU** to any other SKU |

### NSG Rules

- Priority range: **100 to 4096** (lower number = higher priority)
- Rule 100 overrides Rule 200
- Default rules block all inbound traffic

### UDR (User Defined Routes) — Route Priority Order

1. **Longest Prefix Match** — `/24` beats `/16`
2. **User-Defined Route (UDR)**
3. **BGP Routes** (from ExpressRoute/VPN)
4. **System Routes** (default fallback)

#### Next Hop Types

| Next Hop Type | Usage Scenario |
|---|---|
| **Virtual Appliance** | Send traffic to a Firewall or NVA |
| **Virtual Network Gateway** | Forced Tunneling — send internet traffic to on-prem (`0.0.0.0/0`) |
| **Internet** | Bypass firewall, go straight to web |
| **None** | Black Hole — drop the traffic |

> **NVA Requirement:** When Next Hop = Virtual Appliance, the NVA NIC **must** have "IP Forwarding" enabled.

### Service Endpoints vs. Private Link

| Feature | Service Endpoint | Private Link |
|---|---|---|
| IP Address | Public IP of the service | **Private IP** from your VNet |
| On-prem access | ❌ Not supported | ✅ Supported via VPN/ExpressRoute |
| Data exfiltration prevention | Possible (harder) | **Prevented** (tied to specific instance) |
| Cost | Free | Small hourly charge + data processing fee |

**Choose Service Endpoint if:** lowest cost, cloud-to-cloud only, no on-prem needed.  
**Choose Private Link if:** on-prem access required, strict public IP blocking, third-party SaaS connection.

### Load Balancer SKU — #1 Pitfall

> ⚠️ You **cannot** mix Basic and Standard SKUs.

- **Standard LB** requires **Standard SKU Public IPs**
- **Standard SKU IPs** must be **Static**
- **Availability Zones** require **Standard SKU** LBs
- **Standard LB** supports HTTPS health probes and HA Ports; Basic does not

### Load Balancer vs. Application Gateway vs. Traffic Manager vs. Front Door

| Feature | Load Balancer | Application Gateway | Traffic Manager | Front Door |
|---|---|---|---|---|
| OSI Layer | L4 (TCP/UDP) | L7 (HTTP/HTTPS) | DNS (L3) | L7 (HTTP/HTTPS + CDN) |
| Scope | Single VNet/Region | Regional | Global | Global |
| Use Case | VM pools, internal tiers | Web apps, WAF, URL routing | Multi-region failover | Global CDN, WAF, acceleration |
| Internal Support | Yes (ILB) | Yes | Public only | Public + private backends |

### AKS Networking — The 15% Trap

| Mode | How Pods Get IPs | Use When… |
|---|---|---|
| **Kubenet (Basic)** | Private IPs behind the Node's IP (NAT) | Running out of IP addresses in your VNet |
| **Azure CNI (Advanced)** | Every pod gets a real VNet IP | Direct VNet connectivity needed |

### DNS Private Resolver (Hybrid)

- **Inbound Endpoint:** On-prem queries this to resolve Azure DNS
- **Outbound Endpoint:** Azure queries this to resolve on-prem DNS
- Conditional Forwarders belong on the **Resolver**, not the VNet

### Reserved IPs per Subnet

Azure reserves **5 IP addresses** per subnet: `.0`, `.1`, `.2`, `.3`, and the last address.

---

## 6. Storage & Data

### Storage Redundancy

| Type | Copies | Location | Notes |
|---|---|---|---|
| **LRS** | 3 | 1 datacenter | Cheapest, non-critical |
| **ZRS** | 3 | 3 zones (1 region) | Best for regional HA. GPv1 does **NOT** support ZRS |
| **GRS** | 6 | 2 regions | Secondary is pre-defined regional pair (Static) |
| **Object Replication** | — | Custom region | Use for non-paired regions (e.g., East US → West US) |

> ⚠️ **Redundancy Switch Trap:** LRS → GRS: one click. LRS → ZRS: requires **manually moving data**.

### Blob Access Tiers

| Tier | Min Storage Duration | Notes |
|---|---|---|
| **Hot** | None | Frequently accessed |
| **Cool** | **30 days** | Infrequently accessed |
| **Cold** | **90 days** | Long-term backups |
| **Archive** | **180 days** | Offline; **1–15 hr** standard rehydration, **< 1 hr** high priority |

> ⚠️ **Archive Trap:** If the question says "immediate access" or "real-time," Archive is **wrong**.

### Storage Failover (GRS)

1. You must **Manually Initiate Failover** when primary region is down
2. After failover, account becomes **LRS** in the new region
3. You must manually re-enable GRS/GZRS afterwards

### Azure File Sync

**Components:**

1. **Storage Sync Service** — top-level resource
2. **Sync Group** — defines the topology
3. **Cloud Endpoint** — the Azure File Share
4. **Server Endpoint** — the path on the on-prem Windows Server

**Strict 1:1:1 relationship:** One path → One Sync Group → One Cloud Endpoint.

**Cloud Tiering:** Keeps frequently accessed files local; cold files become "shortcuts" (pointers to Azure). Use when your local server can't hold all data.

> ⚠️ **Cross-Pollination Trap:** Multiple Server Endpoints in one Sync Group means files from each folder will eventually appear in **all** other folders (bi-directional sync). Use separate Sync Groups per folder to isolate data.

### SAS & Access Policies

| Concept | Purpose |
|---|---|
| **Access Keys** | Full access to the storage account |
| **SAS Token** | Time-limited, delegated access to specific resources |
| **Stored Access Policy** | Server-side definition for managing/revoking SAS tokens; max **5 per container** |

**Hierarchy:** RBAC > SAS > Keys

### Storage Account Move

- ✅ Can move to a new **Resource Group**
- ⚠️ If it has **Azure File Sync** or **Recovery Services Vault** dependencies, disconnect those first

### Storage Tools

| Tool | Use For |
|---|---|
| **Storage Explorer** | Manual data moves between containers |
| **AzCopy** | Automating / scripting data moves |
| **Azure File Sync** | Continuous local caching from on-prem |

---

## 7. Compute & Availability

### Availability Options

| Option | Protects Against | SLA |
|---|---|---|
| **Availability Sets** | Hardware failure (Fault Domains) + Host updates (Update Domains) | 99.95% |
| **Availability Zones** | Datacenter failure (physically separate DCs) | 99.99% |
| **Azure Site Recovery** | Regional outage (full DR replication) | — |

- **Fault Domains:** Max **2 or 3**
- **Update Domains:** Max **20** (Azure reboots one at a time during patches)

### Redeploy vs. Reapply

| Action | When to use |
|---|---|
| **Redeploy** | Moves VM to a **new host** — fixes host hardware errors |
| **Reapply** | Re-runs provisioning — fixes "Failed" state errors |

### App Service Plans

- The Plan is the **underlying server**. 5 web apps in 1 Standard Plan share the same CPU/RAM.
- You pay **per plan**, not per web app.
- **Region is permanent** for the Plan. To change regions, clone or recreate.
- Moving an App between Plans is allowed within the same region.

### ACR (Azure Container Registry)

- **Admin User:** Must be manually enabled to use a simple password
- **Geo-replication:** Requires **Premium SKU**
- For "minimize latency for global container deployments" → **ACR Premium + Geo-replication**

### Budgets

> Budgets only **alert** — they do **not** shut down resources automatically.

---

## 8. Kubernetes (AKS) Scaling & Storage

### Scaling

| Tool | Scales | Trigger |
|---|---|---|
| **HPA (Horizontal Pod Autoscaler)** | **Pods** (application) | CPU/RAM threshold |
| **Cluster Autoscaler** | **Nodes** (VMs) | When HPA needs more room |
| **Virtual Nodes (ACI Integration)** | Bursts to Container Instances | Unpredictable traffic spikes |

### Storage

| Type | Access Mode | Use When |
|---|---|---|
| **Azure Disks** | `ReadWriteOnce` | Only one node attaches at a time |
| **Azure Files** | `ReadWriteMany` | Multiple nodes/pods read/write simultaneously |

---

## 9. Agents & Vaults Matrix

### The Vaults

| Vault | Backs Up |
|---|---|
| **Recovery Services Vault (IaaS)** | Azure VMs, SQL in Azure VM, on-prem servers via MARS |
| **Backup Vault (PaaS)** | Azure Blobs, Managed Disks, PostgreSQL |

> **Region Rule:** The Vault and the source **must** be in the **same region**.  
> **Deletion Pitfall:** Cannot delete a vault with "Soft Deleted" items. Disable Soft Delete first, or wait 14 days.

### Agent / Extension Reference

| Tool / Agent | Trigger Keyword | Exact Use Case |
|---|---|---|
| **Azure Monitor Agent (AMA)** | **DCR**, "Filtered Logs" | Modern standard. Collects logs from Azure/On-Prem to Log Analytics. |
| **Log Analytics Agent (MMA)** | "Legacy", "OMS" | Old workspace connector. Avoid in new designs. |
| **Dependency Agent** | **"Map View"**, "Connections", "Service Map" | Shows which VMs talk to each other (IP/Port topology). |
| **Network Watcher Agent** | **"Packet Capture"**, ".pcap" | Grabs raw network data from the wire. |
| **LAD / WAD Extension** | "Guest metrics to **Storage Account**" | Ships CPU/RAM data to a Storage Account (not a Workspace). |
| **Boot Diagnostics** | "VM won't boot", "Screenshot" | Shows console screen when OS crashes during startup. |
| **Performance Diagnostics** | "Slow right now" | 15-minute trace for current VM lag. |
| **MARS Agent** | **"Files & Folders"** | Backs up specific files on Windows (not full VM snapshots). |
| **VM Snapshot Extension** | "Full VM Backup", "RSV" | Full disk-level snapshot of an Azure VM. |
| **Connected Machine Agent** | **"Azure Arc"** | Makes AWS/on-prem server visible in Azure for tagging/policy. |
| **Custom Script Extension** | "Run once", "Post-deployment" | Runs a single setup script after VM creation. |
| **Desired State Config (DSC)** | "Consistency", "Prevent Drift" | Ensures a server **stays** configured a certain way over time. |
| **SQL IaaS Agent Extension** | "SQL Automated Patching", "AHB" | Managing SQL inside a VM via Azure Portal. |

---

## 10. Monitoring & Diagnostics

### Diagnostic Toolbox

| Tool | Question to Answer |
|---|---|
| **IP Flow Verify** | "Is my NSG blocking a specific packet?" |
| **Next Hop** | "Why is traffic going to the wrong gateway?" |
| **Connection Troubleshoot** | "Can I reach the target port (443) right now?" |
| **Packet Capture** | Requires the **Network Watcher Agent** extension |
| **Application Insights Profiler** | Find "hot paths" (slow code lines) |

### Azure Monitor — Key Concepts

- **AMA (Azure Monitor Agent):** 2026 standard. Uses **Data Collection Rules (DCR)**.
- **DCE (Data Collection Endpoint):** Required for AMA with Private Links or high-security logging.
- **Log Analytics Workspace (LAW):** Stores logs; uses **KQL** (Kusto Query Language).

---

## 11. VPN Gateway Reference

### Site-to-Site (S2S) vs. Point-to-Site (P2S)

| Feature | S2S | P2S |
|---|---|---|
| Use case | Connect entire branch office | Connect individual remote laptops |
| Gateway type | Route-based (usually) | Always **Route-based** |
| Requires | Local Network Gateway + Shared Key | Certificate or Entra ID auth + VPN client config download |

### Policy-based vs. Route-based

| Feature | Static (Policy-based) | Dynamic (Route-based) |
|---|---|---|
| IKE Version | IKEv1 only | **IKEv2** (recommended) |
| Point-to-Site (P2S) | ❌ Not supported | ✅ Supported |
| BGP Support | ❌ No | ✅ Yes |
| Use Case | Legacy on-prem firewalls | **Everything else** |

### VPN Gateway SKUs

| SKU | Notes |
|---|---|
| **Basic** | No ExpressRoute coexistence support. Cannot resize — must delete and recreate. |
| **VpnGw1** | Minimum for P2S and ExpressRoute backup |

### When P2S Users Must Re-Download the VPN Config

- New VNet Peering added
- Address space (CIDR) changed
- New on-prem route added (S2S transit)
- Root certificate rotated

### ExpressRoute Backup

If ExpressRoute fails, the standard backup is a **Site-to-Site VPN**.

---

## 12. DNS Record Types

| Record | Maps From | Maps To | Exam Trap |
|---|---|---|---|
| **A** | Hostname | IPv4 Address | Breaks if Public IP is **Dynamic** and VM restarts |
| **AAAA** | Hostname | IPv6 Address | Only when IPv6 is specifically mentioned |
| **CNAME** | Subdomain | Another hostname | **Illegal at the root/apex domain** (`contoso.com`) |
| **Alias** | `@` root or subdomain | Azure Resource ID | **Always prefer over A/CNAME** in Azure — auto-updates if IP changes |
| **TXT** | `asuid.www` | Verification string | Used for App Service domain ownership verification (`asuid`) |
| **MX** | `@` root | Mail server URL | Lower priority number = tried **first** |
| **NS** | `@` root | Name server | DNS Delegation — moves zone management (e.g., GoDaddy → Azure DNS) |
| **PTR** | IP Address | Hostname | Reverse lookup — used by mail servers to verify sender |
| **SOA** | `@` root | Admin info | Created automatically. Contains TTL and authority details. |

> **Root Domain Rule:** You **cannot** use a CNAME for `contoso.com`. Use an **Alias Record** instead.  
> **DNS Delegation:** Add an **NS Record** in the parent zone pointing to the subdomain zone's name servers.

---

## 13. Tool Comparison

### NSG vs. ASG vs. UDR

| Concept | Abbreviation | Function | Analogy |
|---|---|---|---|
| **Network Security Group** | NSG | Controls inbound/outbound traffic by IP/Port | Security guard at the door |
| **Application Security Group** | ASG | Groups VMs by workload role (e.g., "Web Servers") for use in NSG rules | Label on the door |
| **User Defined Route** | UDR | Overrides default routing to force traffic through a firewall or appliance | Signpost redirecting all traffic |

### Azure Backup vs. Azure Site Recovery

| Feature | Azure Backup | Azure Site Recovery (ASR) |
|---|---|---|
| Goal | Data protection — restore to a previous point | Business continuity — rapid failover |
| RPO | Hours to daily | **Minutes** |
| Mechanism | Snapshots to Recovery Services Vault | Continuous disk I/O replication |
| Result | Restore a VM, file, or database | Power on replicated VM in secondary region |

### Private IP vs. Public IP Behavior

| IP Type | Behavior |
|---|---|
| **Dynamic Public IP** | Changes when VM is **deallocated** |
| **Static Public IP** | Stays forever |
| **Private IP** | NIC can hold both private and public IP simultaneously |

---

## 14. Numerical Cheat Sheet

| Feature | Magic Number |
|---|---|
| Availability Set — Update Domains (max) | **20** |
| Availability Set — Fault Domains (max) | **2 or 3** |
| NSG Priority Range | **100 to 4096** (65000+ are defaults) |
| Reserved IPs per Subnet | **5** |
| Tags per Resource (max) | **50** |
| Blob Soft Delete Retention | **1 to 365 days** (default: 7) |
| VNet Peerings per VNet (max) | **500** |
| P2S VPN Connections | **128** (Basic) to **10,000** (High SKUs) |
| Managed Disk Size (max) | **32,767 GiB** |
| Resource Groups per Subscription | **980** |
| Point-in-Time Restore — SQL | **7 to 35 days** |
| Stored Access Policies per Container | **5** |
| Archive Rehydration — Standard | **1–15 hours** |
| Archive Rehydration — High Priority | **< 1 hour** |

---

## 15. Final Exam Brain Dump

### Quick Pattern Recognition

| If the question mentions… | The answer is likely… |
|---|---|
| On-premises + huge data | **Data Box** or **Azure File Sync** |
| Least privilege + tags | **Tag Contributor** role |
| Standard LB + high availability | **Availability Zones** |
| Moving a disk | **Detach** it first |
| Move a VM to another region | **Azure Site Recovery (ASR)** |
| On-prem resolving Azure private DNS | **Azure DNS Private Resolver** |
| See how MFA policy affects users without enforcing | **Conditional Access Report-Only mode** |
| Global container image distribution with low latency | **ACR Premium + Geo-replication** |

### Classic Roles Reminder

| Role | Type | Notes |
|---|---|---|
| **Service Administrator / Account Admin** | Classic (legacy) | Avoid in modern designs |
| **Owner** | Modern RBAC | Use for managing Azure Subscriptions |
| **Cost Management + Billing blade** | — | Where you change the Billing owner |

### Immutable Storage

- Use **WORM (Write Once, Read Many)** policies for legal/compliance data that cannot be deleted.
- Use **Stored Access Policy** to revoke SAS tokens without changing the Storage Account Key.

---

*Last updated: 2026 | Based on AZ-104 exam objectives*
