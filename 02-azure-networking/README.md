# 02 – Azure Networking

## Project Overview
This project demonstrates the deployment and configuration of Azure networking infrastructure, including virtual networks, subnet segmentation, and network security controls.

## Environment
- Cloud Platform: Microsoft Azure
- Region: West US 2
- Resource Group: `rg-cloudsec-lab`

## Virtual Network Configuration

| Resource | Configuration |
|---|---|
| Virtual Network | `vnet-cloudsec-lab` |
| Address Space | `10.10.0.0/16` |
| Application Subnet | `snet-app` |
| Application CIDR | `10.10.1.0/24` |
| Management Subnet | `snet-management` |
| Management CIDR | `10.10.2.0/24` |

## Network Security

Two Network Security Groups (NSGs) were deployed and associated with their respective subnets.

| NSG | Associated Subnet |
|---|---|
| `nsg-app` | `snet-app` |
| `nsg-management` | `snet-management` |

### Inbound Security Rules

**Application NSG**
- Rule: `Allow-HTTPS`
- Protocol: TCP
- Destination Port: 443
- Action: Allow
- Priority: 100

**Management NSG**
- Rule: `Allow-Management-HTTPS`
- Protocol: TCP
- Destination Port: 443
- Action: Allow
- Priority: 100

Note: Both lab rules currently use Any as the source. These configurations require further restriction and validation before production use.

## Network Monitoring

Azure Network Watcher was provisioned in West US 2 to support network diagnostics and connectivity troubleshooting.

## Skills Demonstrated
- Azure Virtual Network deployment
- IPv4 addressing and CIDR notation
- Subnet segmentation
- Network Security Group configuration
- Inbound traffic control
- Azure network monitoring

## Future Improvements
- Restrict inbound traffic to approved source IP ranges.
- Deploy virtual machines for connectivity testing.
- Validate NSG rules using Network Watcher.
- Implement additional network security controls.
