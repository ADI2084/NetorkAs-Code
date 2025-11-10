# Cisco ACI and VXLAN Deployment Guide - Infrastructure as Code

## 📋 Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Terraform Deployment](#terraform-deployment)
5. [Ansible Deployment](#ansible-deployment)
6. [Step-by-Step Deployment](#step-by-step-deployment)
7. [Verification](#verification)
8. [Troubleshooting](#troubleshooting)

## Overview

This guide provides a comprehensive approach to deploying Cisco ACI fabric and VXLAN overlay networks using Infrastructure as Code (IaC) practices with Terraform and Ansible.

### Key Features
- ✅ Automated ACI tenant provisioning
- ✅ VXLAN EVPN fabric configuration
- ✅ Multi-tier application deployment
- ✅ Contract-based security policies
- ✅ Version-controlled infrastructure
- ✅ Idempotent configurations

## Architecture

### ACI Fabric Components
```
┌─────────────────────────────────────┐
│    APIC Controller Cluster          │
│  (Management & Policy Definition)   │
└────────────┬────────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
┌───▼────┐      ┌────▼───┐
│ Spine1 │◄────►│ Spine2 │
└───┬────┘      └────┬───┘
    │  ╲          ╱  │
    │   ╲  VXLAN ╱   │
    │    ╲      ╱    │
┌───▼──┐  ╲    ╱  ┌─▼────┐
│Leaf1 │   ╲  ╱   │Leaf2 │
└──┬───┘    ╳     └───┬──┘
   │       ╱ ╲        │
   │      ╱   ╲       │
┌──▼──┐ ╱     ╲  ┌───▼──┐
│Leaf3│◄───────►│Leaf4 │
└──┬──┘         └───┬──┘
   │                │
[Endpoints]    [Endpoints]
```

### VXLAN Overlay
- **Control Plane**: BGP EVPN for MAC/IP distribution
- **Data Plane**: VXLAN encapsulation (UDP 4789)
- **Multicast/Unicast**: BUM traffic handling
- **Fabric-wide VNI**: L2/L3 VNI mapping

## Prerequisites

### Software Requirements
```bash
# Required Software Versions
- Terraform: >= 1.5.0
- Ansible: >= 2.15.0
- Python: >= 3.8
- Cisco ACI Provider: >= 2.0.0
- Cisco Ansible Collection: >= 2.8.0
```

### Hardware Requirements
- Cisco APIC Controller (v5.2+ recommended)
- Cisco Nexus 9000 Series Switches (NX-OS 15.0+)
- Management network connectivity to APIC
- SSH access to switches (for Ansible)

### Python Packages
```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
ansible>=2.15.0
netaddr>=0.8.0
jinja2>=3.0.0
requests>=2.28.0
urllib3>=1.26.0
```

## Terraform Deployment

### Directory Structure
```
aci-terraform/
├── main.tf              # Main configuration
├── variables.tf         # Variable definitions
├── terraform.tfvars     # Variable values (DO NOT commit)
├── outputs.tf           # Output definitions
└── modules/
    ├── tenant/
    ├── networking/
    └── contracts/
```

### Configuration Files

**1. Provider Setup (main.tf)**
```hcl
terraform {
  required_providers {
    aci = {
      source  = "CiscoDevNet/aci"
      version = "~> 2.0"
    }
  }
}

provider "aci" {
  username = var.apic_username
  password = var.apic_password
  url      = var.apic_url
  insecure = true
}
```

**2. Tenant Configuration**
```hcl
resource "aci_tenant" "terraform_tenant" {
  name        = "terraform_tenant"
  description = "Tenant created by Terraform"
}

resource "aci_vrf" "terraform_vrf" {
  tenant_dn   = aci_tenant.terraform_tenant.id
  name        = "terraform_vrf"
  description = "VRF for VXLAN deployment"
}
```

### Deployment Commands

```bash
# 1. Initialize Terraform
terraform init

# 2. Validate configuration
terraform validate

# 3. Plan deployment (dry-run)
terraform plan

# 4. Apply configuration
terraform apply

# 5. View outputs
terraform output

# 6. Destroy resources (cleanup)
terraform destroy
```

## Ansible Deployment

### Directory Structure
```
aci-ansible/
├── ansible.cfg
├── inventory.yml
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── playbook-aci-deploy.yml
│   └── playbook-vxlan-nxos.yml
└── roles/
    ├── aci-tenant/
    ├── aci-networking/
    └── vxlan-config/
```

### Inventory Configuration

**inventory.yml:**
```yaml
all:
  children:
    apic:
      hosts:
        apic1:
          ansible_host: 10.0.0.1
    spine_switches:
      hosts:
        spine1:
          ansible_host: 10.0.1.1
        spine2:
          ansible_host: 10.0.1.2
    leaf_switches:
      hosts:
        leaf1:
          ansible_host: 10.0.2.1
        leaf2:
          ansible_host: 10.0.2.2
```

### Deployment Commands

```bash
# 1. Test connectivity
ansible all -i inventory.yml -m ping

# 2. Validate playbook syntax
ansible-playbook playbook-aci-deploy.yml --syntax-check

# 3. Dry-run (check mode)
ansible-playbook playbook-aci-deploy.yml --check

# 4. Execute deployment
ansible-playbook playbook-aci-deploy.yml -v

# 5. Deploy VXLAN configuration
ansible-playbook playbook-vxlan-nxos.yml -v

# 6. Limit to specific hosts
ansible-playbook playbook-aci-deploy.yml --limit apic1
```

## Step-by-Step Deployment

### Phase 1: Environment Setup

**Step 1: Install Prerequisites**
```bash
# Install Terraform
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Install Ansible
sudo apt update
sudo apt install python3-pip -y
pip3 install ansible

# Install Cisco ACI Collection
ansible-galaxy collection install cisco.aci
ansible-galaxy collection install cisco.nxos
```

**Step 2: Configure Credentials**
```bash
# Create terraform.tfvars
cat > terraform.tfvars << EOF
apic_username = "admin"
apic_password = "YourPassword"
apic_url      = "https://10.0.0.1"
EOF

# Create Ansible vault for sensitive data
ansible-vault create group_vars/vault.yml
# Add: vault_apic_password: YourPassword
```

**Step 3: Verify Connectivity**
```bash
# Test APIC connectivity
curl -k https://10.0.0.1/api/aaaLogin.json \
  -d '{"aaaUser":{"attributes":{"name":"admin","pwd":"password"}}}'

# Test Ansible connectivity
ansible apic -i inventory.yml -m ping
```

### Phase 2: Terraform Deployment

**Step 4: Initialize Terraform**
```bash
cd aci-terraform/
terraform init
```

Expected output:
```
Initializing the backend...
Initializing provider plugins...
- Finding ciscodevnet/aci versions matching "~> 2.0"...
- Installing ciscodevnet/aci v2.10.0...
Terraform has been successfully initialized!
```

**Step 5: Plan Infrastructure**
```bash
terraform plan -out=tfplan
```

Review the plan for:
- Resources to be created
- Dependencies
- No unexpected changes

**Step 6: Apply Configuration**
```bash
terraform apply tfplan
```

Monitor the output for:
- ✅ Tenant creation
- ✅ VRF creation
- ✅ Bridge Domain creation
- ✅ EPG creation
- ✅ Contract configuration

**Step 7: Verify Terraform Deployment**
```bash
# View state
terraform show

# Check specific resources
terraform state list
terraform state show aci_tenant.terraform_tenant
```

### Phase 3: Ansible Deployment

**Step 8: Validate Playbooks**
```bash
cd ../aci-ansible/

# Syntax check
ansible-playbook playbook-aci-deploy.yml --syntax-check

# Dry run
ansible-playbook playbook-aci-deploy.yml --check
```

**Step 9: Deploy ACI Configuration**
```bash
ansible-playbook playbook-aci-deploy.yml -v
```

Expected output per task:
```
TASK [Create Tenant] ***********************
ok: [apic1]

TASK [Create VRF] **************************
ok: [apic1]

TASK [Create Bridge Domain] ****************
changed: [apic1]
```

**Step 10: Deploy VXLAN Configuration**
```bash
ansible-playbook playbook-vxlan-nxos.yml -v
```

Monitor for:
- ✅ Feature enablement
- ✅ NVE interface configuration
- ✅ VNI mapping
- ✅ BGP EVPN configuration

### Phase 4: Verification

**Step 11: Verify ACI Fabric**
```bash
# From APIC CLI
apic1# show tenant terraform_tenant

# Verify EPGs
apic1# show tenant terraform_tenant epg

# Verify Contracts
apic1# show tenant terraform_tenant contract
```

**Step 12: Verify VXLAN**
```bash
# From Leaf Switch
leaf1# show nve peers
leaf1# show bgp l2vpn evpn summary
leaf1# show vxlan vni

# Verify NVE interface
leaf1# show interface nve1

# Verify VNI mapping
leaf1# show vlan
```

**Step 13: Test Connectivity**
```bash
# From endpoints
ping 10.10.10.10  # Test across VNI

# Verify MAC learning
leaf1# show mac address-table dynamic

# Verify EVPN routes
leaf1# show bgp l2vpn evpn
```

## Verification Checklist

### ACI Verification
- [ ] Tenant created successfully
- [ ] VRF configured and active
- [ ] Bridge Domains operational
- [ ] EPGs created with correct BD association
- [ ] Contracts configured and enforced
- [ ] Subnets reachable

### VXLAN Verification
- [ ] NVE interface up
- [ ] BGP EVPN neighbors established
- [ ] VNI-to-VLAN mappings correct
- [ ] EVPN routes advertised
- [ ] MAC address learning functional
- [ ] Inter-VXLAN routing working

### Commands Reference

```bash
# ACI Verification
show tenant <name>
show vrf <name>
show bd <name>
show epg <name>
show contract <name>

# VXLAN Verification
show nve peers
show nve vni
show bgp l2vpn evpn summary
show l2route evpn mac all
show vxlan vni
show interface nve1
show running-config nve
```

## Troubleshooting

### Common Issues

**Issue 1: Terraform Authentication Fails**
```bash
Error: Authentication failed with APIC

Solution:
1. Verify credentials in terraform.tfvars
2. Check APIC URL is correct (https://...)
3. Ensure network connectivity to APIC
4. Test with curl:
   curl -k https://<apic-ip>/api/aaaLogin.json \
     -d '{"aaaUser":{"attributes":{"name":"admin","pwd":"password"}}}'
```

**Issue 2: Ansible Connection Timeout**
```bash
Error: Connection timeout to host

Solution:
1. Verify SSH connectivity: ssh admin@10.0.0.1
2. Check inventory.yml for correct IPs
3. Verify credentials in group_vars
4. Test with: ansible all -i inventory.yml -m ping
```

**Issue 3: VXLAN Peers Not Forming**
```bash
Issue: show nve peers shows no peers

Solution:
1. Verify underlay connectivity
2. Check BGP configuration
3. Verify source interface is up
4. Check multicast group configuration
5. Review routing between loopbacks

Commands:
show ip route
show bgp summary
show interface loopback1
```

**Issue 4: EPG Not Learning Endpoints**
```bash
Issue: No endpoints showing in EPG

Solution:
1. Verify physical port configuration
2. Check VLAN configuration
3. Verify domain association
4. Check EPG to port binding

Commands:
show endpoint
show system internal epmc endpoint
show interface status
```

### Debug Commands

```bash
# Terraform Debug
export TF_LOG=DEBUG
terraform apply

# Ansible Debug
ansible-playbook playbook-aci-deploy.yml -vvv

# ACI Fabric Debug
apic1# moquery -c fvTenant
apic1# moquery -c fvBD

# VXLAN Debug
leaf1# debug-filter nve
leaf1# debug nve all
```

## Best Practices

### 1. Version Control
```bash
# Initialize Git repository
git init
git add *.tf *.yml
git commit -m "Initial ACI configuration"

# .gitignore
*.tfstate
*.tfstate.backup
terraform.tfvars
group_vars/vault.yml
```

### 2. State Management
```bash
# Use remote state for Terraform
terraform {
  backend "s3" {
    bucket = "aci-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### 3. Modular Design
- Separate Terraform modules for each component
- Reusable Ansible roles
- Environment-specific variables

### 4. Security
- Use Ansible Vault for passwords
- Implement RBAC on APIC
- Use jump hosts for access
- Enable audit logging

### 5. Testing
```bash
# Test in lab environment first
terraform workspace new lab
terraform workspace select lab
terraform apply

# Validate before production
ansible-playbook playbook-aci-deploy.yml --check
```

## Additional Resources

- [Cisco ACI Documentation](https://www.cisco.com/c/en/us/support/cloud-systems-management/application-policy-infrastructure-controller-apic/tsd-products-support-series-home.html)
- [Terraform ACI Provider](https://registry.terraform.io/providers/CiscoDevNet/aci/latest/docs)
- [Cisco Ansible Collection](https://galaxy.ansible.com/cisco/aci)
- [VXLAN RFC 7348](https://datatracker.ietf.org/doc/html/rfc7348)
- [BGP EVPN RFC 7432](https://datatracker.ietf.org/doc/html/rfc7432)

## Support

For issues or questions:
- GitHub Issues: [Your Repository]
- Cisco DevNet: https://developer.cisco.com
- Ansible Galaxy: https://galaxy.ansible.com/cisco

---
**Version**: 1.0
**Last Updated**: 2025-11-10
**Author**: Network Automation Team
