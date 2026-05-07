# Terraform AWS EC2 Instance

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision an AWS EC2 instance.

## Project Structure

```
terraform-aws-ec2/
├── provider.tf       # AWS provider and Terraform version configuration
├── main.tf           # EC2 instance resource definition
├── outputs.tf        # Output values (public IP, instance ID, etc.)
└── README.md         # Project documentation
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) v1.0 or higher installed
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured with valid credentials
- An AWS account with permissions to create EC2 instances

## AWS Configuration

Configure your AWS credentials before running Terraform:

```bash
aws configure
```

You will be prompted to enter:
- AWS Access Key ID
- AWS Secret Access Key
- Default region: `ap-south-1`
- Default output format: `json`

## Resources Created

| Resource | Details |
|---|---|
| EC2 Instance | `t2.micro` |
| AMI | `ami-0f58b397bc5c1f2e8` (Amazon Linux, ap-south-1) |
| Tag | `Name = Terraform-Student-Instance` |
| Region | `ap-south-1` (Mumbai) |

## Commands

### 1. Initialize Terraform

Downloads the required AWS provider plugin and sets up the working directory.

```bash
terraform init
```

**Expected output:** Terraform has been successfully initialized!

---

### 2. Plan the Deployment

Previews the changes Terraform will make to your AWS infrastructure. No resources are created at this step.

```bash
terraform plan
```

**Expected output:** `Plan: 1 to add, 0 to change, 0 to destroy.`

---

### 3. Apply the Configuration

Creates the EC2 instance on AWS. You will be prompted to type `yes` to confirm.

```bash
terraform apply
```

To skip the confirmation prompt:

```bash
terraform apply -auto-approve
```

**Expected output:**
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:
instance_id        = "i-xxxxxxxxxxxxxxxxx"
instance_public_ip = "xx.xx.xx.xx"
instance_state     = "running"
```

---

### 4. View Outputs

After apply, you can re-display the output values anytime:

```bash
terraform output
```

---

### 5. Destroy the Infrastructure

Removes all resources created by this Terraform project (to avoid ongoing AWS charges):

```bash
terraform destroy
```

## Output Values

| Output | Description |
|---|---|
| `instance_public_ip` | Public IP address of the EC2 instance |
| `instance_id` | Unique AWS instance identifier |
| `instance_state` | Current state of the instance (e.g., running) |

## Notes

- The `terraform.tfstate` file is generated after `apply` — do **not** delete it; Terraform uses it to track resource state.
- The `.terraform/` directory is auto-generated during `init` and should be added to `.gitignore`.
- Always run `terraform destroy` when done to avoid unexpected AWS charges.

## .gitignore

Add the following to your `.gitignore`:

```
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
*.tfvars
```
