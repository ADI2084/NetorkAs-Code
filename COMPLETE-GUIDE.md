# Complete Cisco ACI & VXLAN Deployment Guide - Infrastructure as Code

## 📚 Complete Documentation Package

This is your complete guide for deploying Cisco ACI fabric and VXLAN overlay networks using Terraform and Ansible.

---

## 📁 Project Structure

```
cisco-aci-vxlan-iac/
│
├── aci-terraform/                 # Terraform configurations
│   ├── main.tf                    # Main Terraform config
│   ├── variables.tf               # Variable definitions
│   ├── terraform.tfvars.example   # Example values
│   └── README.md                  # Terraform documentation
│
├── aci-ansible/                   # Ansible playbooks
│   ├── ansible.cfg                # Ansible configuration
│   ├── inventory.yml              # Inventory file
│   ├── playbook-aci-deploy.yml    # ACI deployment playbook
│   ├── playbook-vxlan-nxos.yml    # VXLAN deployment playbook
│   ├── group_vars/
│   │   └── all.yml                # Global variables
│   └── README.md                  # Ansible documentation
│
└── deployment-guide/              # Documentation
    ├── README.md                  # Full documentation
    ├── QUICK-START.md             # Quick start guide
    ├── COMPLETE-GUIDE.md          # This file
    └── deployment-script.sh       # Automated deployment script
```

---

## 🏗️ Architecture Overview

### Cisco ACI Fabric Architecture

```
                    ┌─────────────────────────────┐
                    │   APIC Controller Cluster   │
                    │  (Policy & Orchestration)   │
                    │    - REST API               │
                    │    - GUI Management         │
                    │    - Policy Repository      │
                    └──────────┬──────────────────┘
                               │ Management & Control
                    ┌──────────┴──────────┐
                    │                     │
            ┌───────▼───────┐     ┌──────▼────────┐
            │  Spine Switch │◄───►│ Spine Switch  │
            │   (Layer 3)   │     │  (Layer 3)    │
            │   - BGP EVPN  │     │  - BGP EVPN   │
            └───────┬───────┘     └──────┬────────┘
                    │ ╲               ╱  │
                    │  ╲   VXLAN    ╱   │
                    │   ╲ Tunnels  ╱    │
                    │    ╲        ╱     │
        ┌───────────▼─┐   ╲      ╱  ┌──▼──────────┐
        │ Leaf Switch │    ╲    ╱   │ Leaf Switch │
        │  (ToR/EoR)  │     ╲  ╱    │  (ToR/EoR)  │
        │  - VTEP     │      ╳      │  - VTEP     │
        │  - VNI Map  │     ╱  ╲    │  - VNI Map  │
        └──────┬──────┘    ╱    ╲   └──────┬──────┘
               │          ╱      ╲         │
        ┌──────▼──────┐  ╱        ╲ ┌─────▼───────┐
        │ Leaf Switch │◄───────────►│ Leaf Switch │
        │  (ToR/EoR)  │             │  (ToR/EoR)  │
        └──────┬──────┘             └──────┬──────┘
               │                           │
        ┌──────▼──────┐             ┌─────▼───────┐
        │  Endpoints  │             │  Endpoints  │
        │  - Servers  │             │  - Servers  │
        │  - VMs      │             │  - VMs      │
        │  - Devices  │             │  - Devices  │
        └─────────────┘             └─────────────┘
```

### VXLAN Encapsulation

```
┌─────────────────────────────────────────────────────────┐
│                  VXLAN Packet Format                    │
├─────────────────────────────────────────────────────────┤
│  Outer Ethernet Header                                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Dest MAC  │ Src MAC  │ EtherType (0x0800)       │  │
│  └──────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  Outer IP Header                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Src IP (VTEP1) │ Dst IP (VTEP2) │ Protocol: UDP │  │
│  └──────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  Outer UDP Header                                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Src Port: Random │ Dst Port: 4789 (VXLAN)       │  │
│  └──────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  VXLAN Header                                           │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Flags │ Reserved │ VNI (24 bits) │ Reserved     │  │
│  └──────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  Inner Ethernet Frame (Original)                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Inner MAC │ Inner IP │ Inner TCP/UDP │ Payload  │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Infrastructure as Code Workflow

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Developer       │     │   Git Repository │     │  APIC Controller │
│  Workstation     │────►│                  │────►│   & Switches     │
│                  │     │  - main.tf       │     │                  │
│  ✓ Terraform     │     │  - *.yml         │     │  ✓ Tenants       │
│  ✓ Ansible       │     │  - Variables     │     │  ✓ VRFs          │
│  ✓ Python        │     │                  │     │  ✓ Bridge Domains│
│  ✓ Git           │     │                  │     │  ✓ EPGs          │
└──────────────────┘     └──────────────────┘     │  ✓ Contracts     │
        │                         │                └──────────────────┘
        │                         │                         │
        ▼                         ▼                         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  1. Code         │     │  2. Version      │     │  3. Automated    │
│     Development  │────►│     Control      │────►│     Deployment   │
│                  │     │                  │     │                  │
│  • Write IaC     │     │  • Commit code   │     │  • Terraform init│
│  • Define policy │     │  • Pull requests │     │  • Terraform apply│
│  • Test locally  │     │  • Code review   │     │  • Ansible run   │
└──────────────────┘     └──────────────────┘     └──────────────────┘
        │                         │                         │
        │                         ▼                         │
        │                ┌──────────────────┐              │
        │                │  CI/CD Pipeline  │              │
        └───────────────►│                  │◄─────────────┘
                         │  • Jenkins       │
                         │  • GitLab CI     │
                         │  • GitHub Actions│
                         │  • Validation    │
                         │  • Testing       │
                         └──────────────────┘
```

---

## 🚀 Complete Deployment Steps

### Phase 1: Prerequisites (15 minutes)

#### 1.1 Install Terraform
```bash
# Download Terraform
cd /tmp
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip

# Install
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify
terraform --version
# Expected output: Terraform v1.6.0
```

#### 1.2 Install Ansible
```bash
# Update system
sudo apt update

# Install Python and pip
sudo apt install -y python3 python3-pip

# Install Ansible
pip3 install ansible

# Verify
ansible --version
# Expected output: ansible [core 2.15.x]
```

#### 1.3 Install Cisco Collections
```bash
# Install ACI collection
ansible-galaxy collection install cisco.aci

# Install NXOS collection
ansible-galaxy collection install cisco.nxos

# Verify installations
ansible-galaxy collection list | grep cisco
```

#### 1.4 Install Python Dependencies
```bash
# Create requirements file
cat > requirements.txt << EOF
ansible>=2.15.0
netaddr>=0.8.0
jinja2>=3.0.0
requests>=2.28.0
urllib3>=1.26.0
EOF

# Install dependencies
pip3 install -r requirements.txt
```

### Phase 2: Configuration (10 minutes)

#### 2.1 Extract Deployment Package
```bash
# Extract the archive
tar -xzf cisco-aci-vxlan-iac.tar.gz

# Navigate to project
cd cisco-aci-vxlan-iac
```

#### 2.2 Configure Terraform
```bash
cd aci-terraform

# Copy example file
cp terraform.tfvars.example terraform.tfvars

# Edit configuration
nano terraform.tfvars
```

**terraform.tfvars content:**
```hcl
# APIC Connection Details
apic_username = "admin"
apic_password = "C1sco12345!"
apic_url      = "https://10.0.0.1"

# Resource Configuration
tenant_name = "production_tenant"
vrf_name    = "production_vrf"
bd_name     = "production_bd"
bd_subnet   = "192.168.10.1/24"
```

#### 2.3 Configure Ansible
```bash
cd ../aci-ansible

# Edit inventory with your environment details
nano inventory.yml
```

**Update these sections:**
```yaml
apic1:
  ansible_host: 10.0.0.1          # Your APIC IP
  ansible_user: admin
  ansible_password: "C1sco12345!" # Your password

spine1:
  ansible_host: 10.0.1.1          # Your spine1 IP

leaf1:
  ansible_host: 10.0.2.1          # Your leaf1 IP
# ... update other hosts
```

#### 2.4 Create Ansible Vault (Recommended)
```bash
# Create encrypted vault for passwords
ansible-vault create group_vars/vault.yml

# You'll be prompted to create a vault password
# Then add:
vault_apic_password: C1sco12345!
vault_switch_password: C1sco12345!

# Save and exit (Ctrl+X, Y, Enter in nano)
```

#### 2.5 Update group_vars
```bash
# Edit global variables
nano group_vars/all.yml
```

Update with your environment:
```yaml
apic_host: "10.0.0.1"
apic_username: "admin"
apic_password: "{{ vault_apic_password }}"  # Use vault

tenant_name: "production_tenant"
vrf_name: "production_vrf"

# Customize other variables as needed
```

### Phase 3: Verification (5 minutes)

#### 3.1 Test APIC Connectivity
```bash
# Test with curl
curl -k https://10.0.0.1/api/aaaLogin.json \
  -d '{"aaaUser":{"attributes":{"name":"admin","pwd":"C1sco12345!"}}}'

# Expected: JSON response with token
```

#### 3.2 Test Ansible Connectivity
```bash
cd aci-ansible

# Test APIC connectivity
ansible apic -i inventory.yml -m ping

# Expected output:
# apic1 | SUCCESS => {
#     "changed": false,
#     "ping": "pong"
# }
```

#### 3.3 Test Terraform
```bash
cd ../aci-terraform

# Validate configuration
terraform validate

# Expected output:
# Success! The configuration is valid.
```

### Phase 4: Terraform Deployment (15 minutes)

#### 4.1 Initialize Terraform
```bash
cd aci-terraform

# Initialize - downloads provider plugins
terraform init
```

**Expected output:**
```
Initializing the backend...

Initializing provider plugins...
- Finding ciscodevnet/aci versions matching "~> 2.0"...
- Installing ciscodevnet/aci v2.10.0...
- Installed ciscodevnet/aci v2.10.0

Terraform has been successfully initialized!
```

#### 4.2 Format and Validate
```bash
# Format Terraform files
terraform fmt

# Validate syntax
terraform validate
```

#### 4.3 Plan Deployment
```bash
# Create execution plan
terraform plan -out=tfplan
```

**Review the plan output:**
```
Terraform will perform the following actions:

  # aci_tenant.terraform_tenant will be created
  + resource "aci_tenant" "terraform_tenant" {
      + name        = "terraform_tenant"
      + description = "Tenant created by Terraform"
    }

  # aci_vrf.terraform_vrf will be created
  + resource "aci_vrf" "terraform_vrf" {
      + name      = "terraform_vrf"
      + tenant_dn = (known after apply)
    }

  # ... more resources

Plan: 15 to add, 0 to change, 0 to destroy.
```

#### 4.4 Apply Configuration
```bash
# Apply the plan
terraform apply tfplan

# Or apply directly (will prompt for confirmation)
terraform apply
```

**Monitor the output:**
```
aci_tenant.terraform_tenant: Creating...
aci_tenant.terraform_tenant: Creation complete after 2s

aci_vrf.terraform_vrf: Creating...
aci_vrf.terraform_vrf: Creation complete after 1s

aci_bridge_domain.terraform_bd: Creating...
aci_bridge_domain.terraform_bd: Creation complete after 2s

...

Apply complete! Resources: 15 added, 0 changed, 0 destroyed.

Outputs:

tenant_id = "uni/tn-terraform_tenant"
vrf_id = "uni/tn-terraform_tenant/ctx-terraform_vrf"
bridge_domain_id = "uni/tn-terraform_tenant/BD-terraform_bd"
```

#### 4.5 Verify Terraform Deployment
```bash
# View all resources
terraform show

# List all resources
terraform state list

# View specific resource
terraform state show aci_tenant.terraform_tenant
```

### Phase 5: Ansible Deployment (20 minutes)

#### 5.1 Validate Playbooks
```bash
cd ../aci-ansible

# Syntax check
ansible-playbook playbook-aci-deploy.yml --syntax-check

# Expected: playbook: playbook-aci-deploy.yml
```

#### 5.2 Dry Run (Check Mode)
```bash
# Perform dry run without making changes
ansible-playbook playbook-aci-deploy.yml --check

# Review what would change
```

#### 5.3 Deploy ACI Configuration
```bash
# Execute the playbook
ansible-playbook playbook-aci-deploy.yml -v

# For more verbose output
ansible-playbook playbook-aci-deploy.yml -vvv
```

**Expected output:**
```
PLAY [Configure Cisco ACI Tenant and Networking] *************************

TASK [Create Tenant] *****************************************************
changed: [apic1]

TASK [Create VRF] ********************************************************
changed: [apic1]

TASK [Create Bridge Domain] **********************************************
changed: [apic1]

TASK [Create BD Subnet] **************************************************
changed: [apic1]

TASK [Create Application Profile] ****************************************
changed: [apic1]

TASK [Create EPGs] *******************************************************
changed: [apic1] => (item={'name': 'web_epg', 'description': 'Web tier'})
changed: [apic1] => (item={'name': 'app_epg', 'description': 'Application tier'})
changed: [apic1] => (item={'name': 'db_epg', 'description': 'Database tier'})

TASK [Create Filter for Web Traffic] *************************************
changed: [apic1]

TASK [Create Filter Entries] *********************************************
changed: [apic1] => (item={'name': 'http', 'port': '80'})
changed: [apic1] => (item={'name': 'https', 'port': '443'})

TASK [Create Contract] ***************************************************
changed: [apic1]

TASK [Create Contract Subject] *******************************************
changed: [apic1]

TASK [Bind Filter to Subject] ********************************************
changed: [apic1]

TASK [Bind Contract to Web EPG (Provider)] *******************************
changed: [apic1]

TASK [Bind Contract to App EPG (Consumer)] *******************************
changed: [apic1]

TASK [Display Deployment Summary] ****************************************
ok: [apic1] => {
    "msg": [
        "Tenant: ansible_tenant created successfully",
        "VRF: ansible_vrf",
        "Bridge Domain: ansible_bd",
        "Application Profile: three_tier_app",
        "EPGs: web_epg, app_epg, db_epg"
    ]
}

PLAY RECAP ***************************************************************
apic1                      : ok=14   changed=13   unreachable=0    failed=0
```

#### 5.4 Deploy VXLAN Configuration
```bash
# Deploy VXLAN EVPN configuration
ansible-playbook playbook-vxlan-nxos.yml -v
```

**Expected output:**
```
PLAY [Configure VXLAN EVPN on Spine Switches] ****************************

TASK [Enable VXLAN Features] *********************************************
changed: [spine1]
changed: [spine2]

TASK [Configure NVE Interface] *******************************************
changed: [spine1]
changed: [spine2]

...

PLAY [Configure VXLAN EVPN on Leaf Switches] *****************************

TASK [Enable Required Features] ******************************************
changed: [leaf1]
changed: [leaf2]
changed: [leaf3]
changed: [leaf4]

TASK [Configure VLANs with VN-Segment] ***********************************
changed: [leaf1] => (item={'vni': 10010, 'vlan': 10})
changed: [leaf1] => (item={'vni': 10020, 'vlan': 20})

...

PLAY RECAP ***************************************************************
spine1                     : ok=4    changed=4    failed=0
spine2                     : ok=4    changed=4    failed=0
leaf1                      : ok=8    changed=8    failed=0
leaf2                      : ok=8    changed=8    failed=0
leaf3                      : ok=8    changed=8    failed=0
leaf4                      : ok=8    changed=8    failed=0
```

### Phase 6: Verification (15 minutes)

#### 6.1 Verify on APIC via CLI
```bash
# SSH to APIC
ssh admin@10.0.0.1

# List all tenants
apic1# show tenant

# Show specific tenant
apic1# show tenant terraform_tenant

# Show VRFs
apic1# show vrf tenant terraform_tenant

# Show Bridge Domains
apic1# show bd tenant terraform_tenant

# Show EPGs
apic1# show epg tenant terraform_tenant

# Show Contracts
apic1# show contract tenant terraform_tenant

# Show endpoints (if any connected)
apic1# show endpoint
```

#### 6.2 Verify on APIC via GUI
```
1. Open browser: https://10.0.0.1
2. Login with credentials
3. Navigate: Tenants → terraform_tenant
4. Verify:
   - VRF exists
   - Bridge Domains configured
   - Application Profiles present
   - EPGs created
   - Contracts configured
```

#### 6.3 Verify VXLAN on Leaf Switches
```bash
# SSH to leaf switch
ssh admin@10.0.2.1

# Verify NVE interface
leaf1# show interface nve1
leaf1# show nve interface

# Verify NVE peers
leaf1# show nve peers

Expected output:
Interface Peer-IP          State LearnType Uptime   Router-Mac       
--------- ---------------  ----- --------- -------- -----------------
nve1      10.0.2.2         Up    CP        00:15:30 5000.0002.0001
nve1      10.0.2.3         Up    CP        00:15:28 5000.0003.0001
nve1      10.0.2.4         Up    CP        00:15:26 5000.0004.0001

# Verify VNI configuration
leaf1# show vxlan vni

Expected output:
VNI        Multicast-group   State Mode Type
---------- ----------------- ----- ---- ----
10010      239.1.1.10        Up    CP   L2
10020      239.1.1.20        Up    CP   L2
10030      239.1.1.30        Up    CP   L2

# Verify BGP EVPN
leaf1# show bgp l2vpn evpn summary

Expected output:
Neighbor        V    AS MsgRcvd MsgSent   Up/Down  State/PfxRcd
10.0.1.1        4 65000    1234    1235  00:15:30 3
10.0.1.2        4 65000    1233    1234  00:15:28 3

# Verify VLAN-VNI mapping
leaf1# show vlan

Expected output:
VLAN  Name                  Status    Ports
----- --------------------- --------- ------------------------
10    VLAN0010              active    
20    VLAN0020              active    
30    VLAN0030              active    

# Verify EVPN routes
leaf1# show bgp l2vpn evpn
leaf1# show l2route evpn mac all
```

#### 6.4 Verify MAC Learning
```bash
# On leaf switch
leaf1# show mac address-table dynamic

Expected output:
VLAN  MAC Address      Type      Ports
----  ---------------  --------  ------
10    0050.5682.1234   dynamic   Eth1/1
10    0050.5682.5678   dynamic   nve1(10.0.2.2)
20    0050.5682.9ABC   dynamic   Eth1/2
```

#### 6.5 Test Connectivity
```bash
# From endpoint in VLAN 10
ping 10.10.10.20  # Another endpoint in same VNI

# From endpoint in different VNI (if routing enabled)
ping 10.10.20.10  # Endpoint in different VNI

# Verify end-to-end connectivity
# Check MTU for VXLAN (should be at least 1550)
ping -M do -s 1500 10.10.10.20
```

---

## 📊 Verification Checklist

### ✅ Terraform Verification
- [ ] Terraform init completed successfully
- [ ] No errors in terraform validate
- [ ] terraform plan shows expected resources
- [ ] terraform apply completed without errors
- [ ] All resources created as shown in terraform state list
- [ ] Outputs display correct resource IDs

### ✅ ACI Fabric Verification
- [ ] Tenant created in APIC
- [ ] VRF configured and operational
- [ ] Bridge Domains exist with correct configuration
- [ ] Subnets configured on Bridge Domains
- [ ] Application Profile created
- [ ] EPGs created and associated with BDs
- [ ] Contracts configured correctly
- [ ] Filters and filter entries present
- [ ] Contract bindings correct (provider/consumer)

### ✅ VXLAN Verification
- [ ] NVE interface operational on all leafs
- [ ] VXLAN features enabled
- [ ] NVE peers established between leafs
- [ ] VNI-to-VLAN mappings correct
- [ ] BGP EVPN neighbors established
- [ ] EVPN routes exchanged
- [ ] Multicast groups configured (if used)
- [ ] MAC address learning functional

### ✅ Connectivity Verification
- [ ] Ping between endpoints in same EPG
- [ ] Ping between endpoints in same VNI across leafs
- [ ] Inter-EPG communication (if contracts allow)
- [ ] Inter-VNI routing (if L3 VNI configured)
- [ ] MTU appropriate for VXLAN encapsulation

---

## 🔧 Troubleshooting Guide

### Issue 1: Terraform Authentication Failed

**Symptoms:**
```
Error: Authentication failed with APIC
```

**Solutions:**
```bash
# 1. Verify APIC connectivity
ping 10.0.0.1

# 2. Test APIC API
curl -k https://10.0.0.1/api/aaaLogin.json \
  -d '{"aaaUser":{"attributes":{"name":"admin","pwd":"password"}}}'

# 3. Check credentials in terraform.tfvars
cat terraform.tfvars | grep password

# 4. Verify APIC URL is correct (https://...)
cat terraform.tfvars | grep apic_url

# 5. Try with insecure = false if using valid cert
```

### Issue 2: Ansible Connection Timeout

**Symptoms:**
```
FAILED! => {"msg": "Connection timeout"}
```

**Solutions:**
```bash
# 1. Test SSH connectivity
ssh admin@10.0.0.1

# 2. Verify inventory file
cat inventory.yml | grep ansible_host

# 3. Test Ansible ping
ansible all -i inventory.yml -m ping

# 4. Check SSH keys
ssh-keygen -R 10.0.0.1  # Remove old key
ssh admin@10.0.0.1      # Accept new key

# 5. Increase timeout in ansible.cfg
echo "timeout = 60" >> ansible.cfg
```

### Issue 3: VXLAN Peers Not Forming

**Symptoms:**
```
leaf1# show nve peers
<No output or incomplete peer list>
```

**Solutions:**
```bash
# 1. Verify underlay routing
leaf1# show ip route
# Ensure loopback IPs are reachable

# 2. Check BGP status
leaf1# show bgp summary

# 3. Verify NVE source interface
leaf1# show run nve
# Check source-interface configuration

# 4. Check for IP connectivity between VTEPs
leaf1# ping 10.0.2.2 source 10.0.2.1

# 5. Verify multicast configuration (if used)
leaf1# show ip mroute

# 6. Check for VXLAN feature enablement
leaf1# show feature | grep nv
```

### Issue 4: No Endpoints in EPG

**Symptoms:**
```
No endpoints showing in EPG or MAC table empty
```

**Solutions:**
```bash
# 1. Verify physical port status
leaf1# show interface status

# 2. Check VLAN configuration
leaf1# show vlan

# 3. Verify EPG to port binding in APIC GUI
# Navigate: Tenants → EPG → Static Ports

# 4. Check endpoint learning
apic1# show endpoint

# 5. Verify domain association
# Check that physical/VMM domain is associated with EPG

# 6. Review EPG encapsulation (VLAN)
# Ensure VLAN on port matches EPG encapsulation
```

### Issue 5: Contract Not Allowing Traffic

**Symptoms:**
```
Ping fails between EPGs even though contract exists
```

**Solutions:**
```bash
# 1. Verify contract relationship
apic1# show contract tenant terraform_tenant

# 2. Check EPG contract bindings
apic1# show epg tenant terraform_tenant

# 3. Verify filter configuration
apic1# show filter tenant terraform_tenant

# 4. Check direction (provider vs consumer)
# Provider EPG = source of traffic
# Consumer EPG = destination of traffic

# 5. Verify contract scope
# Context = within VRF
# Tenant = within tenant
# Global = across tenants

# 6. Check for contract permit logging
# Enable logging to see denied traffic
```

---

## 📈 Performance Optimization

### Terraform Performance
```bash
# Use parallelism for faster apply
terraform apply -parallelism=10

# Enable refresh=false if state is current
terraform apply -refresh=false

# Use targeted applies for specific resources
terraform apply -target=aci_tenant.terraform_tenant
```

### Ansible Performance
```bash
# Increase forks for parallel execution
ansible-playbook playbook.yml --forks=20

# Disable fact gathering if not needed
# Add to playbook: gather_facts: no

# Use strategy: free for independent tasks
# Add to playbook: strategy: free

# Enable pipelining in ansible.cfg
[ssh_connection]
pipelining = True
```

---

## 🔐 Security Best Practices

### 1. Credential Management
```bash
# Use Terraform variables with sensitive = true
variable "apic_password" {
  type      = string
  sensitive = true
}

# Use Ansible Vault for all passwords
ansible-vault encrypt_string 'password' --name 'apic_password'

# Use environment variables
export TF_VAR_apic_password="password"
export ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass
```

### 2. Version Control
```bash
# Create .gitignore
cat > .gitignore << EOF
*.tfstate
*.tfstate.backup
terraform.tfvars
.terraform/
group_vars/vault.yml
EOF

# Never commit sensitive data
git add .gitignore
git commit -m "Add gitignore"
```

### 3. RBAC and Audit
```
1. Create dedicated service accounts
2. Implement least privilege access
3. Enable audit logging on APIC
4. Review logs regularly
5. Use separate credentials per environment
```

---

## 🔄 CI/CD Integration

### GitHub Actions Example
```yaml
name: Deploy ACI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v1
        with:
          terraform_version: 1.6.0
      
      - name: Terraform Init
        run: terraform init
        working-directory: ./aci-terraform
      
      - name: Terraform Plan
        run: terraform plan
        working-directory: ./aci-terraform
        env:
          TF_VAR_apic_password: ${{ secrets.APIC_PASSWORD }}
      
      - name: Terraform Apply
        if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve
        working-directory: ./aci-terraform
        env:
          TF_VAR_apic_password: ${{ secrets.APIC_PASSWORD }}
  
  ansible:
    needs: terraform
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.x'
      
      - name: Install Ansible
        run: |
          pip install ansible
          ansible-galaxy collection install cisco.aci
      
      - name: Run Playbook
        run: ansible-playbook playbook-aci-deploy.yml
        working-directory: ./aci-ansible
        env:
          ANSIBLE_VAULT_PASSWORD: ${{ secrets.VAULT_PASSWORD }}
```

---

## 📚 Additional Resources

### Official Documentation
- [Cisco ACI Documentation](https://www.cisco.com/c/en/us/support/cloud-systems-management/application-policy-infrastructure-controller-apic/tsd-products-support-series-home.html)
- [Terraform ACI Provider](https://registry.terraform.io/providers/CiscoDevNet/aci/latest/docs)
- [Cisco Ansible Collections](https://galaxy.ansible.com/cisco)

### RFCs and Standards
- [RFC 7348 - VXLAN](https://datatracker.ietf.org/doc/html/rfc7348)
- [RFC 7432 - BGP MPLS-Based Ethernet VPN](https://datatracker.ietf.org/doc/html/rfc7432)
- [RFC 8365 - BGP EVPN Overlay Solution](https://datatracker.ietf.org/doc/html/rfc8365)

### Learning Resources
- [Cisco DevNet Learning Labs](https://developer.cisco.com/learning/)
- [Terraform Learn](https://learn.hashicorp.com/terraform)
- [Ansible Documentation](https://docs.ansible.com/)

### Community
- [Cisco DevNet Community](https://community.cisco.com/t5/devnet/ct-p/developer-certifications)
- [Terraform Community](https://discuss.hashicorp.com/c/terraform-core/)
- [Ansible Community](https://forum.ansible.com/)

---

## 📞 Support and Contributing

### Getting Help
- Open an issue on GitHub
- Join Cisco DevNet forums
- Contact your Cisco TAC representative

### Contributing
```bash
# Fork the repository
git clone <your-fork-url>

# Create feature branch
git checkout -b feature/new-enhancement

# Make changes and commit
git commit -m "Add new feature"

# Push to your fork
git push origin feature/new-enhancement

# Create pull request
```

---

## 📋 Appendix

### A. Command Reference

#### Terraform Commands
```bash
terraform init          # Initialize working directory
terraform validate      # Validate configuration
terraform fmt           # Format configuration files
terraform plan          # Create execution plan
terraform apply         # Apply changes
terraform destroy       # Destroy infrastructure
terraform show          # Show current state
terraform state list    # List resources in state
terraform output        # Show output values
terraform refresh       # Update state
terraform import        # Import existing resources
```

#### Ansible Commands
```bash
ansible --version                    # Show version
ansible-playbook playbook.yml        # Run playbook
ansible-playbook playbook.yml --check # Dry run
ansible-playbook playbook.yml -vvv   # Verbose output
ansible-playbook playbook.yml --limit host # Specific host
ansible-vault create file.yml        # Create vault
ansible-vault edit file.yml          # Edit vault
ansible-vault view file.yml          # View vault
ansible all -m ping                  # Test connectivity
ansible-galaxy collection list       # List collections
```

#### APIC Commands
```bash
show tenant                    # List all tenants
show vrf                       # List all VRFs
show bd                        # List all bridge domains
show epg                       # List all EPGs
show contract                  # List all contracts
show endpoint                  # List all endpoints
show fabric-path              # Show fabric topology
show lldp neighbors           # Show LLDP neighbors
```

#### NXOS Commands
```bash
show interface nve1                  # Show NVE interface
show nve peers                       # Show VXLAN peers
show vxlan vni                       # Show VNI info
show bgp l2vpn evpn summary         # BGP EVPN summary
show l2route evpn mac all           # EVPN MAC routes
show mac address-table dynamic       # MAC table
show vlan                            # VLAN info
show run nve                         # NVE config
show feature                         # Enabled features
```

---

**Document Version:** 1.0  
**Last Updated:** 2025-11-10  
**Total Pages:** 25+  
**Deployment Time:** ~60 minutes (full stack)

---

