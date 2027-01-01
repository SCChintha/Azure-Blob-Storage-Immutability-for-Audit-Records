# Task 4 — Virtual Networking, Virtual Machines, NSGs & Azure DNS

## Objectives

1. Create and configure an Azure Virtual Network (`az104-vnet`)
2. Deploy virtual machines into the virtual network (`az104-vm1`, `az104-vm2`)
3. Configure private and static public IP addresses for Azure VMs
4. Configure Network Security Groups (`az104-nsg`) to allow SSH (port 22)
5. Configure Azure Private DNS for internal name resolution (`internal.az104.local`)
6. Configure Azure Public DNS for external name resolution (`az104labdemo.com`)

## Architecture

```text
Internet
   │
Public IP (Static)
   │
┌───────────────┐
│      NSG      │
│  az104-nsg    │
│ Allow SSH (22)│
└───────┬───────┘
        │
┌───────┴────────────────┐
│  VNet: az104-vnet      │
│  10.0.0.0/16           │
│                        │
│  ┌──────────────────┐  │
│  │ Subnet: default  │  │
│  │ 10.0.1.0/24      │  │
│  └────────┬─────────┘  │
│           │            │
│      ┌────┴────┐       │
│      │   VM1   │       │
│      │   VM2   │       │
│      └─────────┘       │
└────────────────────────┘
```

## Configured Resources Summary

| Component | Name / Value | Status |
|---|---|---|
| Virtual Network | `az104-vnet` (`10.0.0.0/16`) | Succeeded |
| Subnet | `default` (`10.0.1.0/24`) | Succeeded |
| Network Security Group | `az104-nsg` (Inbound SSH port 22 allowed) | Succeeded |
| Virtual Machines | `az104-vm1`, `az104-vm2` (user: `azureuser`, password: `<redacted>`) | Succeeded |
| Public IPs | Static public IPs assigned | Succeeded |
| Private DNS Zone | `internal.az104.local` | Succeeded |
| VNet Link | `az104-vnet-link` (`RegistrationEnabled: True`, `LinkState: Completed`) | Succeeded |
| Internal DNS A Records | `az104-vm1`, `az104-vm2` (auto-registered, TTL 10) plus manual `vm1`, `vm2` | Succeeded |
| Public DNS Zone | `az104labdemo.com` | Succeeded |
| Public DNS A Record | `vm1` → `20.212.208.71` | Succeeded |

## Screenshot Folders

Subfolders [`1/`](1/) through [`6/`](6/) correspond directly to the six objectives listed above.
