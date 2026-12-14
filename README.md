# Lab 03: Modernizing to PaaS and Securing Secrets

**Author:** Jhante Charles
**Estimated Time:** 60 minutes
**Difficulty:** Intermediate
**Cloud Platform:** Microsoft Azure
**Walkthrough Video:** [Watch the Loom walkthrough](INSERT_LOOM_LINK)

---

## Overview

In Lab 02 I built a 2-tier web application on Azure with a web server VM and a database server VM that I managed myself. In this lab I refactored that design. I deleted the self-managed database VM and replaced it with Azure SQL Database, a fully managed Platform as a Service (PaaS) offering. I then locked down the database credentials using Azure Key Vault and gave the web server a way to retrieve them without a password ever being typed into code or stored on the server.

This pattern is commonly called **lift and modernize**, and it is one of the most common moves a cloud engineer makes on the job.

## What This Lab Covers

- Decommissioning `vm-db-01`, along with its OS disk and network interface, from Lab 02
- Deploying an Azure SQL Server and an Azure SQL Database (`sqldb-app`) on the Basic DTU tier
- Deploying an Azure Key Vault using the Azure RBAC permission model
- Storing the SQL admin password as a secret (`SqlAdminPassword`)
- Enabling a system-assigned Managed Identity on `vm-web-01`
- Granting that identity read-only access to Key Vault secrets using the **Key Vault Secrets User** role
- Validating the database is live using Azure Monitor metrics

## Architecture

```
┌─────────────────────────────────────────────────────┐
│ rg-lab03-[yourname]                                 │
│                                                     │
│ ┌──────────────┐       ┌──────────────────────┐     │
│ │ vm-web-01    │──────▶│ Azure Key Vault      │     │
│ │ (from Lab 02)│       │ kv-lab03-[yourname]  │     │
│ │              │       │ Secret: SQL Password │     │
│ │ [Managed     │       └──────────────────────┘     │
│ │  Identity    │                                    │
│ │  Enabled]    │       ┌──────────────────────┐     │
│ │              │──────▶│ Azure SQL Database   │     │
│ └──────────────┘       │ sqldb-app            │     │
│                        └──────────────────────┘     │
│                                                     │
│ ✖ vm-db-01 (DELETED, replaced by Azure SQL)         │
└─────────────────────────────────────────────────────┘
```

**The flow:** `vm-web-01` uses its Managed Identity to retrieve the SQL password from Key Vault, then uses that password to connect to Azure SQL Database. At no point is the password stored in code or on the server.

> Note: `vm-web-01` itself lives in `rg-lab02-[yourname]`. The new Lab 03 resources live in `rg-lab03-[yourname]`.

## Skills Demonstrated

| Skill | Where It Shows Up |
|---|---|
| IaaS to PaaS migration | Replacing the database VM with Azure SQL Database |
| Secrets management | Storing the SQL password in Azure Key Vault |
| Identity based access | System-assigned Managed Identity on the web VM |
| Least privilege | Administrator role for the lab author, Secrets User role for the VM |
| Cost awareness | Basic DTU tier, Development workload, LRS backups, full resource deletion |
| Observability | Azure Monitor metrics on the database |

## Prerequisites

- An active Azure subscription
- Lab 02 completed, with `vm-web-01` running in `rg-lab02-[yourname]`
- Week 3 video modules completed

**To verify Lab 02 is ready:** open the Azure Portal, go to Resource groups, open `rg-lab02-[yourname]` and confirm `vm-web-01` shows a status of Running. If it is stopped, start it and wait for it to reach Running before you continue.

## Naming Convention

| Resource | Name | Notes |
|---|---|---|
| Resource Group | `rg-lab03-[yourname]` | e.g. `rg-lab03-jcharles` |
| SQL Server | `sql-server-[yourname]` | Globally unique, all lowercase |
| SQL Database | `sqldb-app` | Exact name, no changes |
| Key Vault | `kv-lab03-[yourname]` | Globally unique |
| Region | East US (preferred) | Use the closest available US region if needed |

Some resources, like SQL Servers and Key Vaults, get a public DNS hostname, so no two can share a name anywhere in Azure.

## Lab Phases

### Phase 1: Decommission the Old Database VM
Delete `vm-db-01`, its OS disk and its network interface from `rg-lab02-[yourname]`. A stopped VM still costs money for its disk and IP, so full deletion is the correct practice. Do **not** delete the resource group or `vm-web-01`.

### Phase 2: Deploy Azure SQL Database (PaaS)
Create a SQL Server and a database named `sqldb-app` using SQL authentication. Key settings:

- Remove the "Free offer" banner before configuring, otherwise the DTU option will not appear
- Workload environment set to **Development**
- Purchasing model set to **DTU-based**, service tier set to **Basic** (about $4.99/month)
- Backup storage redundancy set to **Locally-redundant (LRS)**
- Networking set to **Public endpoint**, allow Azure services, add current client IP
- Microsoft Defender for SQL set to **Not now** to avoid extra cost

### Phase 3: Deploy Azure Key Vault
Create `kv-lab03-[yourname]` in the Standard tier using the **Azure role-based access control** permission model. Leave purge protection disabled so the vault can be fully deleted during cleanup. Then assign yourself the **Key Vault Administrator** role, because with RBAC nobody has access by default, including the person who created the vault.

### Phase 4: Store the SQL Password as a Secret
Create a secret named `SqlAdminPassword` containing the SQL admin password. Once stored, Key Vault intentionally hides the value.

### Phase 5: Enable Managed Identity and Grant Access
1. Enable a **system-assigned Managed Identity** on `vm-web-01`
2. On the Key Vault, add a role assignment giving that identity the **Key Vault Secrets User** role

This role is read-only for secret values, which is exactly what the VM needs and nothing more.

### Phase 6: Validate with Azure Monitor
Open `sqldb-app`, go to Monitoring, then Metrics, and chart **DTU percentage** with the **Max** aggregation. Any visible line, even near zero, confirms the database is live and being monitored. If your database ended up on the Free Serverless tier, use **CPU percentage** instead.

## Key Design Decisions

**Why replace the VM with Azure SQL?** With a VM, I own the OS patching, backups and availability. With Azure SQL Database, Microsoft handles all of it.

**Why Key Vault instead of a config file?** Config files can be exposed, read by anyone with server access or committed to source control. Key Vault keeps the password in one secure, audited location.

**Why a Managed Identity?** It lets the VM prove who it is to Azure without a stored credential. There is no password to leak because there is no password.

**Why two different roles?** I need Key Vault Administrator to set up the vault. The VM only needs Key Vault Secrets User to read from it. Same vault, two identities, two very different levels of access.

## Troubleshooting

| Issue | Likely Cause | Resolution |
|---|---|---|
| SQL Database creation fails | Server name already taken | Make the name more unique, such as adding a birth year |
| Database is on Free General Purpose Serverless after deployment | Free offer was not removed before creation | Do not change tiers after deployment. Use CPU percentage as the metric in Phase 6, and remove the offer first next time |
| `vm-web-01` does not appear in the role assignment picker | Identity not saved or still propagating | Confirm the Object ID exists on the Identity page, wait 60 seconds and retry |
| "You are unauthorized to view these contents" on Key Vault Secrets | Your account has no RBAC role on the vault | Assign yourself Key Vault Administrator under Access control (IAM), wait 1 to 2 minutes and refresh |
| Metrics chart shows no data | New database has not emitted metrics yet | Wait 5 minutes and refresh |
| Database created with the wrong name | Database name field was not cleared before creation | Azure cannot rename databases. Delete it and recreate it as `sqldb-app` on the existing server |

## Key Concepts

| Term | Definition |
|---|---|
| PaaS | A managed cloud service where the provider handles the underlying infrastructure |
| IaaS | You manage the VM and everything on it |
| Azure SQL Database | A fully managed relational database service based on SQL Server |
| Azure Key Vault | A secure store for secrets, keys and certificates |
| Secret | A sensitive value, like a password or API key, stored securely in Key Vault |
| Managed Identity | An identity automatically assigned to an Azure resource, with no password required |
| RBAC Role Assignment | Granting an identity permission to act on a resource by assigning a standard role |
| Key Vault Secrets User | A built-in role granting read-only access to secret values |
| Least Privilege | Granting only the minimum permissions needed to do a task |
| Observability | Monitoring metrics, logs and traces to understand system health |
| DTU | Database Transaction Unit, a bundled measure of compute, memory and I/O |
| LRS | Locally-redundant storage, where data is replicated within a single datacenter |

## Lab Completion Checklist

- [ ] `vm-db-01`, its OS disk and its NIC have been deleted from `rg-lab02-[yourname]`
- [ ] `vm-web-01` is still running in `rg-lab02-[yourname]`
- [ ] Azure SQL Database `sqldb-app` is deployed on the Basic tier in `rg-lab03-[yourname]`
- [ ] Azure Key Vault `kv-lab03-[yourname]` is deployed in `rg-lab03-[yourname]`
- [ ] Secret `SqlAdminPassword` is created and Enabled in Key Vault
- [ ] System-assigned Managed Identity is enabled on `vm-web-01` with an Object ID present
- [ ] `vm-web-01` has the **Key Vault Secrets User** role on the Key Vault (RBAC)
- [ ] Azure Monitor Metrics chart is confirmed showing DTU percentage for `sqldb-app`

## Clean Up

To avoid ongoing charges, delete everything when you are finished:

1. Go to Resource groups and open `rg-lab03-[yourname]`
2. Click **Delete resource group**
3. Type the resource group name to confirm and click **Delete**

This removes the SQL Server, SQL Database and Key Vault in one action.

If you are also finished with Lab 02, repeat the same steps for `rg-lab02-[yourname]`. Do not delete Lab 02 resources if you plan to continue to Lab 04.

## What I Would Do Differently

The lab confirms the role assignment exists, but it never proves the VM can actually read the secret. If I ran it again, I would SSH into `vm-web-01`, use its Managed Identity to request a token, call Key Vault and retrieve `SqlAdminPassword`. Then I would remove the role assignment and confirm the same request fails. A role assignment existing and an identity successfully reading a secret are two different things, and the second one is the real proof.

## Repository Structure

```
.
├── README.md
├── Lab03-PaaS-Key-Vault-SOP.pdf
└── screenshots/
    └── (add your lab screenshots here)
```

## About This Series

This lab is part of a structured series I am working through to build the skills of a cloud engineer. Each lab focuses on a skill the role depends on, and I document every one so others on a similar path can follow along.

Feedback is welcome. If you spot something I should be doing better, open an issue or leave a comment.

---

*Lab 03 | Modernizing to PaaS and Securing Secrets | Author: Jhante Charles*
