# 03 – Compute Infrastructure

## Project Overview

This project demonstrates the configuration and management of Azure compute infrastructure, focusing on virtual machine architecture, compute sizing, operating system selection, storage configuration, and security controls.

The objective is to understand how Azure compute resources are deployed, connected to virtual networks, secured, and monitored in a cloud environment.

## Environment

- Cloud Platform: Microsoft Azure
- Subscription: Azure for Students
- Resource Group: `rg-cloudsec-lab`
- Region: East US

## Compute Architecture

| **Component** | **Purpose** |
|---|---|
| Azure Virtual Machine | Provides scalable cloud-based compute capacity |
| Virtual Machine Size | Defines CPU, memory, and performance capabilities |
| Operating System | Provides the Windows or Linux server environment |
| Network Interface (NIC) | Connects the VM to an Azure virtual network |
| Managed Disk | Provides persistent storage for the VM |
| Network Security Group (NSG) | Controls inbound and outbound network traffic |

## Virtual Machine Configuration

*Planned configuration — deployment details will be documented after implementation.*

| **Configuration** | **Planned Value** |
|---|---|
| VM Name | `vm-cloudsec-lab` |
| Operating System | To be determined |
| Virtual Network | `vnet-cloudsec-lab` |
| Subnet | `snet-app` |
| Public IP | Not planned initially |
| Disk Type | To be determined |
| Authentication | Secure administrative access |

## Compute Security

The lab will explore Azure compute security practices, including:

- Restricting administrative access.
- Applying Network Security Groups (NSGs).
- Avoiding unnecessary public IP exposure.
- Using secure authentication methods.
- Applying operating system security updates.
- Following least-privilege access principles.

## Storage Configuration

The project will examine Azure Managed Disks and their role in providing persistent storage for virtual machines.

Areas of focus include:

- Operating system disks.
- Data disks.
- Disk performance tiers.
- Storage redundancy and availability.
- Disk encryption concepts.

## Monitoring and Management

Azure monitoring capabilities will be explored to understand compute resource health and performance.

- Azure Monitor.
- VM performance metrics.
- Resource utilization.
- Boot diagnostics.
- Availability and health monitoring.

## Skills Demonstrated

- Azure compute architecture.
- Virtual machine configuration.
- Windows and Linux server concepts.
- VM sizing and resource planning.
- Azure networking integration.
- Managed disk fundamentals.
- Cloud infrastructure security.
- Compute monitoring and management.

## Future Improvements

- Deploy a low-cost Azure virtual machine.
- Configure secure administrative access.
- Validate VM-to-subnet connectivity.
- Evaluate NSG traffic restrictions.
- Configure monitoring and diagnostics.
- Explore infrastructure deployment using Terraform.
- Document security findings and remediation recommendations.

**Note:** This project uses a personal Azure learning environment and contains no employer or DoD configurations or data.
