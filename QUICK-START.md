# 🚀 Quick Start Guide - Cisco ACI/VXLAN as Code

## Prerequisites Installation (5 minutes)

### Step 1: Install Terraform
```bash
# Download Terraform
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform --version
```

### Step 2: Install Ansible
```bash
# Install Ansible
sudo apt update
sudo apt install python3-pip -y
pip3 install ansible

# Install Cisco collections
ansible-galaxy collection install cisco.aci
ansible-galaxy collection install cisco.nxos
```

### Step 3: Install Python Requirements
```bash
pip3 install netaddr jinja2 requests urllib3
```

## Configuration (3 minutes)

### Step 4: Configure Terraform Variables
```bash
cd aci-terraform/

# Copy example file
cp terraform.tfvars.example terraform.tfvars

# Edit with your values
nano terraform.tfvars
```

**terraform.tfvars:**
```hcl
apic_username = "admin"
apic_password = "YourPassword123!"
apic_url      = "https://10.0.0.1"
```

### Step 5: Configure Ansible Inventory
```bash
cd ../aci-ansible/

# Edit inventory with your APIC IP
nano inventory.yml
```

Update:
```yaml
apic1:
  ansible_host: 10.0.0.1  # Your APIC IP
```

### Step 6: Create Ansible Vault
```bash
# Create vault for password
ansible-vault create group_vars/vault.yml

# Add this content:
vault_apic_password: YourPassword123!
```

## Deployment (10 minutes)

### Option A: Automated Deployment Script
```bash
cd ../deployment-guide/
./deployment-script.sh
```

Select option 1 for full deployment.

### Option B: Manual Deployment

**Step 7: Deploy with Terraform**
```bash
cd ../aci-terraform/

# Initialize
terraform init

# Plan
terraform plan

# Apply
terraform apply
```

**Step 8: Deploy with Ansible**
```bash
cd ../aci-ansible/

# Test connectivity
ansible apic -i inventory.yml -m ping

# Deploy ACI configuration
ansible-playbook playbook-aci-deploy.yml

# Deploy VXLAN (if applicable)
ansible-playbook playbook-vxlan-nxos.yml
```

## Verification (2 minutes)

### Step 9: Verify Deployment
```bash
# Check Terraform state
cd ../aci-terraform/
terraform show

# Verify on APIC
ssh admin@10.0.0.1
apic1# show tenant terraform_tenant
apic1# show epg
```

### Step 10: Test Connectivity
```bash
# From leaf switch
ssh admin@10.0.2.1
leaf1# show nve peers
leaf1# show vxlan vni
leaf1# show bgp l2vpn evpn summary
```

## Common Commands

### Terraform
```bash
# View resources
terraform state list

# Destroy everything
terraform destroy

# Format files
terraform fmt

# Validate config
terraform validate
```

### Ansible
```bash
# Dry run
ansible-playbook playbook-aci-deploy.yml --check

# Verbose output
ansible-playbook playbook-aci-deploy.yml -vvv

# Specific host
ansible-playbook playbook-aci-deploy.yml --limit apic1
```

## Troubleshooting

### Issue: Authentication Failed
```bash
# Test APIC login
curl -k https://10.0.0.1/api/aaaLogin.json \
  -d '{"aaaUser":{"attributes":{"name":"admin","pwd":"password"}}}'
```

### Issue: Ansible Connection Timeout
```bash
# Test SSH
ssh admin@10.0.0.1

# Test Ansible
ansible all -i inventory.yml -m ping
```

### Issue: Terraform Provider Error
```bash
# Reinstall provider
rm -rf .terraform/
terraform init
```

## File Structure
```
.
├── aci-terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── terraform.tfvars
├── aci-ansible/
│   ├── inventory.yml
│   ├── playbook-aci-deploy.yml
│   ├── playbook-vxlan-nxos.yml
│   └── group_vars/
│       └── all.yml
└── deployment-guide/
    ├── README.md
    ├── QUICK-START.md
    └── deployment-script.sh
```

## Next Steps

1. ✅ Review the full README.md for detailed information
2. ✅ Customize configurations for your environment
3. ✅ Set up version control (Git)
4. ✅ Implement CI/CD pipeline
5. ✅ Create backup/restore procedures

## Support Resources

- Full Documentation: See README.md
- Terraform Docs: https://registry.terraform.io/providers/CiscoDevNet/aci
- Ansible Docs: https://galaxy.ansible.com/cisco/aci
- Cisco DevNet: https://developer.cisco.com

---
**Total Time**: ~20 minutes from zero to deployed
