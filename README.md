# # 🏗️ Terraform-AWS-VPN

[![OpsStation](https://img.shields.io/badge/Made%20by-OpsStation-blue?style=flat-square&logo=terraform)](https://www.opsstation.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Terraform](https://img.shields.io/badge/Terraform-1.13%2B-purple.svg?logo=terraform)](#)
[![CI](https://github.com/OpsStation/terraform-aws-ec2/actions/workflows/ci.yml/badge.svg)](https://github.com/OpsStation/terraform-aws-ec2/actions/workflows/ci.yml)

> 🌩️ **A production-grade, reusable AWS Ec2 module by [OpsStation](https://www.opsstation.com)**
> Designed for reliability, performance, and security — following AWS networking best practices.
---

## 🏢 About OpsStation

**OpsStation** delivers **Cloud & DevOps excellence** for modern teams:
- 🚀 **Infrastructure Automation** with Terraform, Ansible & Kubernetes
- 💰 **Cost Optimization** via scaling & right-sizing
- 🛡️ **Security & Compliance** baked into CI/CD pipelines
- ⚙️ **Fully Managed Operations** across AWS, Azure, and GCP

> 💡 Need enterprise-grade DevOps automation?
> 👉 Visit [**www.opsstation.com**](https://www.opsstation.com) or email **hello@opsstation.com**

---
## 🌟 Features

- ✅ Deploys and manages **AWS Site-to-Site VPN** for secure hybrid connectivity
- ✅ Automatically creates and attaches the **Virtual Private Gateway (VGW)**
- ✅ Creates and configures the **Customer Gateway (CGW)** for on-premises routers/firewalls
- ✅ Establishes **highly available dual IPsec tunnels** with automatic failover
- ✅ Supports both **static routing** and **dynamic routing with BGP**
- ✅ Provides full **tunnel configuration details** for device setup
- ✅ Supports custom **inside tunnel CIDRs**, **pre-shared keys (PSK)**, and **BGP ASN**
- ✅ Integrates seamlessly with existing **VPCs and AWS network infrastructure**
- ✅ Enables tagging and naming conventions through the **Labels module**
- ✅ Follows AWS best practices for **network security**, **redundancy**, and **reliability**
- ✅ Fully compatible with other **OpsStation Terraform network modules**

# Example

```hcl
# Create EC2 instances
module "vpn" {
  source                                    = "git::https://github.com/opsstation/terraform-aws-vpn.git?ref=v1.0.0"
  name                                      = local.name
  environment                               = local.environment
  vpc_id                                    = module.vpc.vpc_id
  customer_ip_address                       = "115.160.246.74"
  local_ipv4_network_cidr                   = "0.0.0.0/0"
  remote_ipv4_network_cidr                  = module.vpc.vpc_cidr_block
  vpn_connection_static_routes_destinations = ["10.80.1.0/24"]

}
```

### 🔐 Outputs (AWS VPN Module)

| Name                           | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| `customer_gateway_id`         | The **ID of the Customer Gateway (CGW)** created for the on-prem device.   |
| `vpn_connection_id`           | The **ID of the AWS VPN Connection** with dual IPsec tunnels.               |
| `virtual_private_gateway_id`  | The **ID of the Virtual Private Gateway (VGW)** attached to the VPC.       |
| `tunnel1_address`             | The **outside IP address** of **Tunnel 1**.                                |
| `tunnel2_address`             | The **outside IP address** of **Tunnel 2**.                                |
| `tunnel1_inside_cidr`         | The **inside tunnel CIDR** configured for **Tunnel 1**.                    |
| `tunnel2_inside_cidr`         | The **inside tunnel CIDR** configured for **Tunnel 2**.                    |
| `tunnel1_pre_shared_key`      | The **pre-shared key (PSK)** assigned to **Tunnel 1**.                     |
| `tunnel2_pre_shared_key`      | The **pre-shared key (PSK)** assigned to **Tunnel 2**.                     |
| `bgp_asn`                     | The **BGP ASN** configured for the Customer Gateway (if BGP is enabled).   |
| `vpn_routes`                  | A list of **routes** associated with the VPN Connection.                   |
| `tags`                        | A mapping of **tags** assigned to all created VPN resources.               |

### ☁️ Tag Normalization Rules (AWS)

| Cloud | Case      | Allowed Characters | Example                            |
|--------|-----------|------------------|------------------------------------|
| **AWS** | TitleCase | Any              | `Name`, `Environment`, `CostCenter` |

---
### 💙 Maintained by [OpsStation](https://www.opsstation.com)
> OpsStation — Simplifying Cloud, Securing Scale.
