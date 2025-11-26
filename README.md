# AWS VPC Security Lab

A hands-on cloud security project focused on designing and securing a custom Virtual Private Cloud (VPC) inside AWS. This lab demonstrates key cloud security skills including network segmentation, routing, IAM least privilege, and EC2 hardening.

---

## 🔹 Project Architecture

**VPC CIDR:** 10.0.0.0/16  
**Subnets:**  
- Public Subnet A (10.0.1.0/24)  
- Public Subnet B (10.0.2.0/24)  
- Private Subnet A (10.0.10.0/24)  
- Private Subnet B (10.0.11.0/24)  

**Core Components:**  
- Internet Gateway  
- NAT Gateway  
- Public route table  
- Private route table  
- Bastion host (public subnet)  
- Hardened EC2 instance (private subnet)

(Insert diagram here later)

---

## 🔹 Security Controls Implemented
- Security Groups with least privilege  
- NACLs configured for public/private segmentation  
- IAM roles and policies using least-privilege principles  
- EC2 hardened (SSH restrictions, firewall, updates, no public access)  
- Logging + monitoring (VPC Flow Logs optional)

---

## 🔹 Tools Used
- AWS Console  
- AWS CLI  
- IAM  
- EC2  
- VPC / Subnets  
- Security Groups  
- NACLs  

---

## 🔹 What I Learned
- How AWS handles network segmentation  
- How NACLs and Security Groups differ  
- Proper routing for public vs. private networks  
- Hardening EC2 instances in private subnets  
- IAM least privilege applied in real environments  

---

## 🔹 To-Do / Future Improvements
- Add VPC Flow Logs  
- Add CloudWatch alarms  
- Add GuardDuty for threat monitoring  
- Deploy using Terraform instead of console  

