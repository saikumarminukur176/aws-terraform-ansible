# AWS Infrastructure Using Terraform & Ansible

A practical, end-to-end lab demonstrating how **Terraform** (Infrastructure as Code) and **Ansible** (Configuration Management) work together to provision an AWS network and EC2 instance, install Nginx, publish a web page, verify it live, and tear everything down cleanly.

---

## Architecture Overview

```mermaid
flowchart LR
    DEV["Developer Machine (Mac)"] -->|"1. terraform apply (IAM User)"| AWS["AWS Account (us-east-2)"]
    subgraph AWS["AWS VPC: 10.20.0.0/16"]
        IGW["Internet Gateway"] --> RT["Public Route Table (0.0.0.0/0 -> IGW)"]
        RT --> SUB["Public Subnet: 10.20.1.0/24 (us-east-2a)"]
        SUB --> SG["Security Group (SSH 22: Admin IP / HTTP 80: Anywhere)"]
        SG --> EC2["EC2 Instance (t3.micro, Ubuntu 24.04)"]
    end
    DEV -->|"2. ansible-playbook site.yml (SSH + .pem)"| EC2
    USER["Browser"] -->|"3. http://<EC2_PUBLIC_IP>"| EC2
```

**Core Principle:**
- **Terraform** creates and destroys **cloud infrastructure** (VPC, subnet, firewall, EC2 server).
- **Ansible** connects over SSH and configures **software inside the server** (updates `apt`, installs Nginx, copies `index.html`, starts the service).

---

## File System Explained

```text
projects/aws-terraform-ansible/
├── .gitignore                  # Prevents secrets, state, and local files from being committed
├── README.md                   # This documentation guide
├── terraform/                  # Infrastructure-as-Code (provisions AWS resources)
│   ├── versions.tf             # Terraform version, AWS provider plugin, and region
│   ├── variables.tf            # Input variable declarations (no hardcoded secrets)
│   ├── terraform.tfvars.example # Template showing required variables (safe to commit)
│   ├── terraform.tfvars        # Your real values (region, key name, IP, instance type) [gitignored]
│   ├── main.tf                 # Core AWS resources (AMI lookup, VPC, subnet, IGW, SG, EC2)
│   ├── outputs.tf              # Prints useful values after apply (IP, instance ID, URL)
│   ├── .terraform/             # Downloaded AWS provider plugins created by terraform init [gitignored]
│   ├── .terraform.lock.hcl     # Pins exact provider checksums for reproducibility
│   └── terraform.tfstate       # Tracks real AWS resource IDs managed by Terraform [gitignored]
└── ansible/                    # Configuration Management (sets up software on EC2)
    ├── ansible.cfg             # Default inventory path and SSH behavior
    ├── inventory.ini           # Target EC2 host IP, SSH username, and .pem key path
    ├── site.yml                # Playbook defining tasks to install and run Nginx
    └── templates/
        └── index.html          # Static HTML page deployed to /var/www/html/index.html
```

### Detailed File-by-File Breakdown

#### Root Files
| File | Purpose | Committed to Git? |
| :--- | :--- | :--- |
| `.gitignore` | Blocks `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfplan`, `*.pem`, and `terraform.tfvars` from ever being pushed to GitHub. | Yes |
| `README.md` | Explains the architecture, folder layout, execution steps, and troubleshooting lessons. | Yes |

#### `terraform/` Folder
| File | Purpose |
| :--- | :--- |
| `versions.tf` | Declares `required_version = ">= 1.5.0"`, downloads `hashicorp/aws` (`~> 5.0`), and configures `provider "aws" { region = var.aws_region }`. |
| `variables.tf` | Declares inputs (`aws_region`, `key_name`, `admin_cidr`, `instance_type`) so the same code works across regions, accounts, and IPs. |
| `terraform.tfvars.example` | Safe template you copy to `terraform.tfvars` (`cp terraform.tfvars.example terraform.tfvars`). |
| `terraform.tfvars` | Supplies your actual values (`aws_region = "us-east-2"`, `key_name = "<KEY_NAME>"`, `admin_cidr = "<YOUR_PUBLIC_IP>/32"`, `instance_type = "t3.micro"`). Excluded from Git via `.gitignore`. |
| `main.tf` | Creates all 7 AWS resources in dependency order: (1) `aws_vpc.project` (`10.20.0.0/16`), (2) `aws_subnet.public` (`10.20.1.0/24` in `${var.aws_region}a`), (3) `aws_internet_gateway.igw`, (4) `aws_route_table.public`, (5) `aws_route_table_association.public`, (6) `aws_security_group.web` (SSH `22` restricted to `var.admin_cidr`, HTTP `80` open to `0.0.0.0/0`), (7) `aws_instance.web` (Ubuntu 24.04 via `data "aws_ami" "ubuntu"`, encrypted 10 GB `gp3` root disk). |
| `outputs.tf` | Prints `instance_id`, `instance_public_ip`, and `web_url` (`http://<public_ip>`) right after `terraform apply`. |
| `.terraform/` | Local cache created by `terraform init` containing the AWS provider binary. |
| `.terraform.lock.hcl` | Locks exact provider version and hashes so everyone runs the same plugin version. |
| `terraform.tfstate` | Terraform's source of truth mapping code resources to real AWS IDs. Never commit to Git (can contain sensitive metadata). |

#### `ansible/` Folder
| File | Purpose |
| :--- | :--- |
| `ansible.cfg` | Sets `inventory = inventory.ini` (so you don't need `-i inventory.ini` every time), `host_key_checking = False` (for disposable lab VMs only), and `interpreter_python = auto_silent`. |
| `inventory.ini` | Defines host group `[web]`, EC2 IP (`ansible_host`), SSH user (`ubuntu`), and private key path (`ansible_ssh_private_key_file`). *Quote the path if a folder name contains spaces!* |
| `site.yml` | Playbook executed with `sudo` (`become: true`) containing 4 idempotent tasks: update `apt` cache, install `nginx`, copy `templates/index.html` to `/var/www/html/index.html` (`0644`, `root:root`), and start/enable the `nginx` service. |
| `templates/index.html` | HTML content served by Nginx (`Welcome to AWS!`). |

---

## How We Implemented It (Step by Step)

### 1. Installed & Verified Local Tools
Verified all required CLI tools were available:
```bash
terraform -version   # Terraform v1.14.8
ansible --version    # ansible [core 2.22.1]
aws --version        # aws-cli/2.34.19
```

### 2. Created an IAM User & Configured AWS CLI
We learned an important AWS distinction:
- **IAM Access Key** (`AKIA...` + 40-char Secret Access Key) -> used by **AWS CLI & Terraform** to create AWS resources.
- **EC2 Key Pair** (`Devops_Projects`, `.pem` file) -> used by **SSH & Ansible** to log in to the EC2 server.

Steps performed:
1. Created IAM user **`terraform-lab`** in AWS Console with **`AmazonEC2FullAccess`** and **`AmazonVPCFullAccess`** (no console password needed).
2. Created a CLI Access Key pair and configured it locally (never commit or share keys):
   ```bash
   aws configure
   # AWS Access Key ID: <your AKIA... key>
   # AWS Secret Access Key: <your 40-char secret key>
   # Default region name: us-east-2
   # Default output format: json
   ```
3. Verified authentication:
   ```bash
   aws sts get-caller-identity
   ```
4. Confirmed the existing EC2 key pair name in `us-east-2`:
   ```bash
   aws ec2 describe-key-pairs --region us-east-2 \
     --query 'KeyPairs[*].[KeyName,KeyPairId]' --output table
   # Returned: Devops_Projects | key-05e6b0a7132f99cf2
   ```

### 3. Validated Terraform & Ansible Files Locally
Before touching AWS, we checked formatting, configuration validity, and playbook syntax:
```bash
cd terraform
terraform init
terraform fmt -check
terraform validate        # Success! The configuration is valid.

cd ../ansible
ansible-playbook --syntax-check site.yml
```

### 4. Filled in `terraform/terraform.tfvars`
Retrieved the current public IP (`curl -s https://checkip.amazonaws.com`) and updated `terraform.tfvars`:
```hcl
aws_region    = "us-east-2"
key_name      = "Devops_Projects"
admin_cidr    = "<YOUR_PUBLIC_IP>/32"   # Always use /32 for SSH, never 0.0.0.0/0
instance_type = "t3.micro"
```

### 5. Previewed & Provisioned AWS Resources (Terraform)
```bash
cd terraform
terraform plan            # Previewed: 7 to add, 0 to change, 0 to destroy
terraform apply           # Provisioned all 7 resources in ~44s
terraform output          # Returned instance_id, instance_public_ip, web_url
```
Resources created in `us-east-2`:
- `aws_vpc.project`
- `aws_subnet.public`
- `aws_internet_gateway.igw`
- `aws_route_table.public`
- `aws_route_table_association.public`
- `aws_security_group.web`
- `aws_instance.web` (`t3.micro`, Ubuntu 24.04)

### 6. Configured Nginx on EC2 (Ansible)
1. Updated `ansible/inventory.ini` with the `instance_public_ip` output and quoted `.pem` path:
   ```ini
   [web]
   aws_web ansible_host=<EC2_PUBLIC_IP> ansible_user=ubuntu
   [web:vars]
   ansible_ssh_private_key_file="/path/to/Key pair/Devops_Projects.pem"
   ```
2. Locked down `.pem` file permissions (required by SSH):
   ```bash
   chmod 400 "/path/to/Key pair/Devops_Projects.pem"
   ```
3. Tested SSH connectivity and ran the playbook:
   ```bash
   cd ../ansible
   ansible web -m ping          # aws_web | SUCCESS => {"ping": "pong"}
   ansible-playbook site.yml    # ok=5  changed=3  unreachable=0  failed=0
   ```

### 7. Verified the Live Website
```bash
curl -i http://<EC2_PUBLIC_IP>
# HTTP/1.1 200 OK
# Server: nginx/1.24.0 (Ubuntu)
# <h1>Welcome to AWS!</h1>
```

### 8. Cleaned Up AWS Resources (Cost Control)
Destroyed all 7 temporary lab resources cleanly so there are no ongoing charges:
```bash
cd ../terraform
terraform destroy            # Destroy complete! Resources: 7 destroyed.
```

---

## Real-World Lessons & Troubleshooting Encountered

| Issue We Hit | Why It Happened | How We Fixed It |
| :--- | :--- | :--- |
| `IncompleteSignature` / `AuthFailure ... got 'aws'` | A shell command (`aws sts get-caller-identity`) was accidentally pasted into the `AWS Access Key ID` prompt. | Cleared `~/.aws/credentials` and re-ran `aws configure` with the real IAM key. |
| `SignatureDoesNotMatch` | The Access Key ID and Secret Access Key did not match (or the region was typed at the Secret Key prompt). | Created a fresh CLI Access Key pair and carefully matched each prompt. |
| Used `key-05e6b0a7132f99cf2` instead of `Devops_Projects` | Terraform's `aws_instance.key_name` requires the **Key Pair Name**, not the `key-...` ID. | Looked up the Name via `aws ec2 describe-key-pairs --region us-east-2`. |
| `Error: No configuration files` | Ran `terraform apply` from `aws-terraform-ansible/` instead of `aws-terraform-ansible/terraform/`. | Switched into `terraform/` before running Terraform commands. |
| `Error acquiring the state lock` | Two `terraform apply` commands ran at the same time; Terraform locked `terraform.tfstate` to protect it. | Waited for the first run to finish cleanly. |
| Space in `.pem` folder path (`Key pair/`) | Unquoted paths with spaces split into multiple arguments in Ansible/SSH. | Wrapped the path in double quotes in `inventory.ini` and ran `chmod 400`. |

---

## Production Upgrades (Next Level)
This lab uses one public EC2 instance for simplicity. For a production environment:
- Move application instances into **private subnets** across **multiple Availability Zones** behind an **Application Load Balancer (ALB)** with HTTPS (ACM).
- Replace SSH + `.pem` keys with **AWS Systems Manager Session Manager (SSM)** and **OIDC / IAM Roles**.
- Store Terraform state remotely in **S3 (KMS encrypted + versioned)** with **DynamoDB state locking**.
- Keep `host_key_checking = True` in `ansible.cfg` and manage `known_hosts` properly.
- Add **Auto Scaling**, **CloudWatch monitoring/alerts**, and automated **backups**.
