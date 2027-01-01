# Azure Blob Storage Immutability for Audit Records

A hands-on Microsoft Azure cloud security project demonstrating **Write Once, Read Many (WORM)** immutable storage for audit and financial records using **time-based retention policies**, **legal holds**, and **blob versioning** — alongside the AZ-104 lab tasks (`24CC3046`).

---

## Table of Contents

- [Project Abstract](#project-abstract)
- [Course & Team Details](#course--team-details)
- [Problem Statement, Use Cases & Key Bottlenecks](#problem-statement-use-cases--key-bottlenecks)
- [Services & Technologies Used](#services--technologies-used)
- [Architecture & Workflow](#architecture--workflow)
- [Practical Implementation & Verification](#practical-implementation--verification)
- [Repository Structure](#repository-structure)
- [Final Implementation Evidence](#final-implementation-evidence)
- [AZ-104 Lab Tasks (Tasks 1–5)](#az-104-lab-tasks-tasks-15)
- [Presentations, Guides & Certification](#presentations-guides--certification)
- [Future Scope & References](#future-scope--references)

---

## Project Abstract

This project demonstrates how **locked immutability policies** in Azure Blob Storage protect audit and financial records from modification or deletion for a specified period. Once a locked policy is enabled, its retention duration cannot be reduced, providing storage-engine-level protection against both accidental deletion and malicious tampering — even from privileged administrators.

The project also examines the two primary operational bottlenecks administrators encounter: understanding the **irreversible nature of locked policies**, and choosing properly between a **time-based retention policy** and a **legal hold**. See [docs/Project Abstract.txt](docs/Project%20Abstract.txt) and the full 11-page guide in [docs/AZURE PROJECT INFORMATION.pdf](docs/AZURE%20PROJECT%20INFORMATION.pdf).

---

## Course & Team Details

| Field | Details |
|---|---|
| **Course** | `24CC3046` — Microsoft Certified: Azure Administrator Associate (AZ-104) |
| **Institution** | K L University — Computer Science & Engineering |
| **Academic Year** | 2026–27 |
| **Project Cohort / Team** | PO23 · Team 227 (`T023, T125, T227` — shared problem statement) |
| **Guide** | Dr. Lakshmi Patibandla, Associate Professor |
| **Course Portal** | https://pbl2030.vercel.app/ |

### Team Members

| Roll Number | Name |
|---|---|
| `2400030039` | C Sai Charan (Chintha Sai Charan) |
| `2400030618` | G Kowshik Srinivas |
| `2400030539` | P J Aravind Kumar |
| `2400032216` | K Ram Praveen Reddy |

### Evaluation Breakdown (`Azure Proj Details.txt`)

| Component | Weight |
|---|---|
| Proposal and design review | 8% |
| MidTerm progress review | 10% |
| Final working demonstration | 14% |
| Documentation and use case mapping | 5% |
| Individual viva | 3% |
| **Total** | **40%** |

---

## Problem Statement, Use Cases & Key Bottlenecks

### Core Requirement

Once an audit or financial record is written to storage, it must remain protected from overwrite, modification, and deletion for a defined retention period or while a legal hold is active. Azure enforces this at the **storage engine level**, independent of application code or RBAC permissions.

### Use Cases

1. **Financial Records Retained for 7 Years** — Fixed-duration **time-based retention** (e.g., 2,555 days ≈ 7 years) keeps ledger and transaction records unmodifiable until expiry, after which they become deletable again (no auto-deletion).
2. **External Audit & Compliance Readiness** — Verifiable policy configuration (retention duration, lock state, legal hold tags) and compliance reporting provide third-party proof aligned with standards such as SEC 17a-4(f), FINRA, and CFTC.

### Key Bottlenecks & Mitigations

| Bottleneck | Why It Matters | Mitigation |
|---|---|---|
| **Locked policies cannot be reduced** | Once locked, retention can only be extended — never shortened or unlocked. | Test with an **unlocked** policy and short duration in non-prod first; require a second reviewer before locking in production. |
| **Legal hold vs. time-based retention** | Time-based = fixed, auto-expiring duration; legal hold = indefinite named tag (`audit2026`), removed manually. | Ask *"Do we know the exact end date?"* Yes → time-based; No → legal hold. Layer both when a retained record enters investigation. |

---

## Services & Technologies Used

| Technology / Service | Purpose |
|---|---|
| **Azure Blob Storage (`StorageV2`, `Standard_LRS`)** | Scalable object storage hosting audit records (`audit-001.json`) |
| **Immutable Blob Storage (WORM)** | Enforces time-based retention and legal hold protection at the storage engine level |
| **Blob Versioning** | Tracks blob versions across updates as a data-protection foundation |
| **Azure CLI / Azure Cloud Shell (PowerShell)** | Provisions resources, applies/locks policies, and runs tamper tests |
| **Azure Portal** | Visual verification of storage accounts, containers, networking, and IAM |
| **Microsoft Entra ID & Azure RBAC** | Identity management and least-privilege access (`Storage Blob Data Contributor`, `--auth-mode login`) |
| **Resource Groups & Resource Locks** | Organizing resources, cross-RG moves, and `CanNotDelete` locks (Lab Task 3) |
| **Azure VNet, NSG, VMs & Azure DNS** | Networking, SSH access control, private & public DNS zones (Lab Task 4) |
| **Azure Files** | Managed SMB/NFS file shares (Lab Tasks 2 & 5) |

---

## Architecture & Workflow

```mermaid
flowchart TD
    App["Audit Application / Azure CLI"] --> SA["Azure Storage Account (auditimmutability7655)<br/>StorageV2 · Standard_LRS · Blob Versioning Enabled"]
    SA --> Container["Container: audit-records"]
    Container --> Blob["Blob: audit-001.json"]
    Container --> TBR["Time-Based Retention Policy<br/>1 Day (Demo) · State: Locked"]
    Container --> LH["Legal Hold<br/>Tag: audit2026 · hasLegalHold: true"]
    TBR --> WORM["Immutable WORM Enforcement"]
    LH --> WORM
    WORM --> Read["READ: Allowed"]
    WORM --> Delete["DELETE: Blocked"]
    WORM --> Modify["MODIFY / OVERWRITE: Blocked"]
```

### End-to-End Implementation Steps

1. Create resource group (`rg-blob-immutability`)
2. Create GPv2 storage account (`auditimmutability7655`) with HTTPS-only enabled
3. Enable Blob Versioning
4. Create blob container (`audit-records`)
5. Upload original audit record (`audit-001.json`)
6. Create 1-day **unlocked** time-based retention policy
7. Test `DELETE` (blocked: `BlobImmutableDueToPolicy`)
8. Test `OVERWRITE` (blocked: `BlobImmutableDueToPolicy`)
9. Apply legal hold with tag `audit2026`
10. **Lock** the time-based retention policy
11. Retest `DELETE` & `OVERWRITE` (blocked: `BlobImmutableDueToLegalHold`)
12. Download and read `audit-001.json` to confirm integrity
13. Capture Cloud Shell & Portal evidence screenshots
14. Compile final presentation and verification report

Full ASCII diagrams are preserved in [docs/ArchitectureDiagram.txt](docs/ArchitectureDiagram.txt).

---

## Practical Implementation & Verification

All commands and live outputs below are recorded in [docs/Verification.txt](docs/Verification.txt).

### Deployed Azure Resources

| Parameter | Verified Value |
|---|---|
| Resource Group | `rg-blob-immutability` |
| Location | `southeastasia` |
| Storage Account | `auditimmutability7655` |
| Kind / SKU | `StorageV2` / `Standard_LRS` |
| Blob Versioning | `true` |
| Container | `audit-records` |
| Audit Blob | `audit-001.json` (`BlockBlob`, `Hot`, `233` bytes, `application/json`) |
| Retention Policy | `default` — **1 day**, State: **Locked** *(demo window; use e.g. 2,555 days in prod)* |
| Legal Hold | `hasLegalHold: true`, tag: `audit2026` |

### Test Results

| Test Case | Expected | Actual | Result |
|---|---|---|---|
| Upload `audit-001.json` | Allowed | Uploaded (`233` bytes) | PASS |
| Delete blob (unlocked retention) | Blocked | `ErrorCode: BlobImmutableDueToPolicy` | PASS |
| Overwrite blob (unlocked retention) | Blocked | `ErrorCode: BlobImmutableDueToPolicy` | PASS |
| Apply legal hold (`audit2026`) | Allowed | `hasLegalHold: true` | PASS |
| Lock 1-day retention policy | Locked | `State: Locked` | PASS |
| Delete blob (locked + legal hold) | Blocked | `ErrorCode: BlobImmutableDueToLegalHold` | PASS |
| Overwrite blob (locked + legal hold) | Blocked | `ErrorCode: BlobImmutableDueToLegalHold` | PASS |
| Download & read original record | Allowed & intact | `FINANCIAL_RECORD_CREATED`, `25000 INR`, `SUCCESS` | PASS |

### Key Verification Commands (Azure Cloud Shell — PowerShell)

```powershell
$RG="rg-blob-immutability"
$STORAGE="auditimmutability7655"
$CONTAINER="audit-records"
$BLOB="audit-001.json"

# 1. Verify retention policy (1 day, Locked)
az storage container immutability-policy show `
  --account-name $STORAGE `
  --container-name $CONTAINER `
  --output table

# 2. Verify legal hold (audit2026)
az storage container legal-hold show `
  --account-name $STORAGE `
  --container-name $CONTAINER `
  --output json

# 3. Verify DELETE is blocked
az storage blob delete `
  --account-name $STORAGE `
  --container-name $CONTAINER `
  --name $BLOB `
  --auth-mode login

# 4. Verify OVERWRITE is blocked
az storage blob upload `
  --account-name $STORAGE `
  --container-name $CONTAINER `
  --name $BLOB `
  --file ./modified-audit.json `
  --auth-mode login `
  --overwrite true

# 5. Verify READ / integrity (download then inspect)
az storage blob download `
  --account-name $STORAGE `
  --container-name $CONTAINER `
  --name $BLOB `
  --file ./final-verification.json `
  --auth-mode login

Get-Content ./final-verification.json
```

Expected downloaded record:

```json
{
  "auditId": "AUDIT-001",
  "transactionId": "TXN-2026-001",
  "userId": "STUDENT-001",
  "action": "FINANCIAL_RECORD_CREATED",
  "amount": 25000,
  "currency": "INR",
  "timestamp": "2026-09-26T10:00:00Z",
  "status": "SUCCESS"
}
```

### Evidence Checklist

1. Storage Account created with Blob Versioning enabled
2. `audit-records` container containing `audit-001.json`
3. Time-based retention policy (1 day, `Unlocked`)
4. `DELETE` rejected (`BlobImmutableDueToPolicy`)
5. `OVERWRITE` rejected (`BlobImmutableDueToPolicy`)
6. Legal hold active (`hasLegalHold: true`, tag `audit2026`)
7. Time-based retention policy `Locked`
8. Final `DELETE` & `OVERWRITE` rejected (`BlobImmutableDueToLegalHold`)
9. `audit-001.json` confirmed intact via `az storage blob list`
10. Original JSON record downloaded and verified readable

---

## Repository Structure

```text
.
├── README.md
├── certificates/
│   └── azure exam certificate.pdf          # 24CC3046 / AZ-104 certification exam certificate
├── docs/
│   ├── AZURE PROJECT INFORMATION.pdf       # 11-page project & industry guide
│   ├── ArchitectureDiagram.txt             # ASCII architecture & 14-step workflow
│   ├── Azure Proj Details.txt              # Course, team, and grading rubric notes
│   ├── Project Abstract.txt                # Project abstract
│   └── Verification.txt                    # Full Azure CLI verification commands & outputs
├── presentations/
│   ├── Azure Blob Storage Immutability for Audit Records.pptx   # Proposal / midterm deck (15 slides)
│   └── Final_Presentation.pptx                                  # Final project deck (12 slides)
├── final-implementation/
│   ├── 01-setup-resource-group/            # Variable setup & rg-blob-immutability (4 screenshots)
│   ├── 02-storage-and-blob-upload/         # Storage account, versioning, container & upload (21 screenshots)
│   ├── 03-unlocked-retention-policy/       # 1-day unlocked policy & delete test (4 screenshots)
│   ├── 04-modify-overwrite-test/           # Overwrite rejection & initial download test (5 screenshots)
│   └── 05-final-verification/              # Locked policy, legal hold, blocked tests & final read (14 screenshots)
└── labs/
    ├── task-1-azure-storage/               # Session 1 deck, Practical-1.docx & 6 screenshots
    ├── task-2-entra-id/                    # Session 2 deck, Task 2 lab doc, PDF guide, NOTES.md & screenshots/
    ├── task-3-resource-management/         # Session 3 deck, resource move/lock diagram & 4 screenshots
    ├── task-4-networking-dns/              # Session 4 deck, cleaned TASK 4.md & subfolders 1–6 (35 screenshots)
    └── task-5-storage-rbac-files/          # Session 5 deck, resource tree & subfolders 1–5 (16 screenshots)
```

---

## Final Implementation Evidence

| Folder | Screenshots | Contents |
|---|---|---|
| [01-setup-resource-group/](final-implementation/01-setup-resource-group/) | 4 | Azure Cloud Shell variables, account verification, and creating `rg-blob-immutability` |
| [02-storage-and-blob-upload/](final-implementation/02-storage-and-blob-upload/) | 21 | Creating `auditimmutability7655`, enabling versioning, creating `audit-records`, uploading `audit-001.json` |
| [03-unlocked-retention-policy/](final-implementation/03-unlocked-retention-policy/) | 4 | Creating 1-day `Unlocked` retention policy, testing delete rejection & verifying blob survival |
| [04-modify-overwrite-test/](final-implementation/04-modify-overwrite-test/) | 5 | Attempting overwrite with `audit-001-modified.json`, verifying rejection & downloading original blob |
| [05-final-verification/](final-implementation/05-final-verification/) | 14 | Combined evidence: unlocked checks, `Locked` policy, `audit2026` legal hold, blocked delete/overwrite & final read |

---

## AZ-104 Lab Tasks (Tasks 1–5)

| Task | Folder | Summary |
|---|---|---|
| **Task 1** | [labs/task-1-azure-storage/](labs/task-1-azure-storage/) | GPv2 Storage Account, Blob container (`studentfiles`), encryption, Storage Explorer, AzCopy & object replication (`AZ-104_SESSION1.pptx`, `Practical-1.docx`, 6 screenshots) |
| **Task 2** | [labs/task-2-entra-id/](labs/task-2-entra-id/) | Microsoft Entra ID identities, assigned/dynamic groups, tenants & B2B guests; plus Blob Storage & Azure Files guide (`azure practical-2.pdf`). See [NOTES.md](labs/task-2-entra-id/NOTES.md) for K L University tenant permission & Basic-for-EDU licensing constraints (`screenshots/`, 8 screenshots) |
| **Task 3** | [labs/task-3-resource-management/](labs/task-3-resource-management/) | Moving an Azure Storage Account between resource groups (to `rg-task3-move`) alongside `disk-lab-01`, and applying/testing a `Cannot Delete` Resource Lock ([TASK 3.txt](labs/task-3-resource-management/TASK%203.txt), 4 screenshots) |
| **Task 4** | [labs/task-4-networking-dns/](labs/task-4-networking-dns/) | VNet (`az104-vnet`, `10.0.0.0/16`), subnet (`10.0.1.0/24`), VMs (`az104-vm1`, `az104-vm2`), static public IPs, NSG (`az104-nsg`, SSH port 22), Private DNS (`internal.az104.local`) & Public DNS (`az104labdemo.com`) ([TASK 4.md](labs/task-4-networking-dns/TASK%204.md), subfolders `1/`–`6/`, 35 screenshots) |
| **Task 5** | [labs/task-5-storage-rbac-files/](labs/task-5-storage-rbac-files/) | VM (`az104-task5-vm`), Storage Account (`az104st76955` in `rg-task5-storage`), Blob container (`lab-container/sample.txt`), Azure Files share (`lab-files/azurefile.txt`), and RBAC (`Storage Blob Data Contributor`) ([task5.txt](labs/task-5-storage-rbac-files/task5.txt), subfolders `1/`–`5/`, 16 screenshots) |

---

## Presentations, Guides & Certification

- **[presentations/Azure Blob Storage Immutability for Audit Records.pptx](presentations/Azure%20Blob%20Storage%20Immutability%20for%20Audit%20Records.pptx)** — 15-slide proposal/midterm presentation covering problem context, literature survey, system design, and project timeline.
- **[presentations/Final_Presentation.pptx](presentations/Final_Presentation.pptx)** — 12-slide final presentation covering WORM architecture, Azure CLI implementation steps, time-based retention, legal hold, testing results, and future scope.
- **[docs/AZURE PROJECT INFORMATION.pdf](docs/AZURE%20PROJECT%20INFORMATION.pdf)** — 11-page beginner-to-industry reference guide covering concepts, bottlenecks, FAQ, mentor guidance, and compliance considerations.
- **[certificates/azure exam certificate.pdf](certificates/azure%20exam%20certificate.pdf)** — `24CC3046` (*Microsoft Certified: Azure Administrator Associate*) certification examination achievement certificate.

---

## Future Scope & References

### Future Scope

- Integrate with a real audit-generating application instead of manual JSON uploads
- Replace interactive login with **Managed Identity**
- Add **Azure Monitor** diagnostic logging and alerts on blocked delete/modify attempts
- Generate automated compliance reports for auditors
- Adopt **version-level immutability** for granular per-blob retention

### References

- Microsoft Learn — *Overview of immutable storage for blob data*
- Microsoft Learn — *Container-level WORM policies for immutable blob data*
- Microsoft Learn — *Configure immutability policies for containers*
- Putz, B., Menges, F., & Pernul, G. (2019). *A secure and auditable logging infrastructure based on permissioned blockchain.* Computers & Security, 87.
- Ahmad, A., Saad, M., & Mohaisen, A. (2019). *Secure and transparent audit logs with BlockAudit.* J. Network & Computer Applications, 145.
- Ozdayi, M. S., Kantarcioglu, M., & Malin, B. (2020). *Leveraging blockchain for immutable logging and querying across multiple sites.* BMC Medical Genomics.
- Pourmajidi, W., & Miranskyy, A. (2018). *Logchain: Blockchain-assisted log storage.* IEEE IC2E.
