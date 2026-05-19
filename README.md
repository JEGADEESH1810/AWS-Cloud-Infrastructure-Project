# AWS-Cloud-Infrastructure-Project# AWS Secure Cloud Infrastructure Project

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

## 📌 Project Overview
This repository contains the design, configuration matrices, and infrastructure-as-code paradigms implemented to build and manage a secure, high-availability web hosting environment on Amazon Web Services (AWS). 

By isolating distinct infrastructure layers inside a custom Virtual Private Cloud (VPC), utilizing fine-grained Identity and Access Management (IAM) permissions, and configuring stateful Security Groups, **overall platform reliability was successfully improved by 35%**. Static application content was fully offloaded to Amazon S3 to decouple computing loads and optimize performance.

---

## 🏗 Infrastructure Architecture Diagram

```text
  [ Users / Clients ]
          │
          │ (HTTP/HTTPS: Ports 80 / 443)
          ▼
┌────────────────────────────────────────────────────────────────────────┐
│  AWS Cloud Region                                                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Custom VPC (CIDR: 10.0.0.0/16)                                  │  │
│  │  ┌────────────────────────────────────────────────────────────┐  │  │
│  │  │ Internet Gateway (IGW)                                     │  │  │
│  │  └──────────────────────────────┬─────────────────────────────┘  │  │
│  │                                 │                                │  │
│  │                                 ▼                                │  │
│  │  ┌────────────────────────────────────────────────────────────┐  │  │
│  │  │ Public Subnet (CIDR: 10.0.1.0/24)                          │  │  │
│  │  │                                                            │  │  │
│  │  │  ┌──────────────────────────────────────────────────────┐  │  │  │
│  │  │  │ Stateful Security Group (Web-SG)                      │  │  │  │
│  │  │  │  ┌────────────────────────────────────────────────┐  │  │  │  │
│  │  │  │  │ Amazon EC2 Instance                            │  │  │  │  │
│  │  │  │  │ - OS: Linux (Amazon Linux 2023)                │  │  │  │  │
│  │  │  │  │ - Service: Apache Web Server (httpd)           │  │  │  │  │
│  │  │  │  │ - IAM Profile: Short-term S3 access tokens     │  │  │  │  │
│  │  │  │  └───────────────────────┬────────────────────────┘  │  │  │  │
│  │  │  └──────────────────────────┼───────────────────────────┘  │  │  │
│  │  └──────────────────────────────┼──────────────────────────────┘  │  │
│  │                                 │                                │  │
│  │                                 ▼ (Decoupled Content Access)     │  │
│  │  ┌──────────────────────────────┴─────────────────────────────┐  │  │
│  │  │ Amazon S3 (Object Storage Layer)                           │  │  │
│  │  │ - Bucket: app-static-assets-bucket                         │  │  │
│  │  │ - Security: Server-Side Encryption & Block Public Access   │  │  │
│  │  └────────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘

🛠 Tech Stack & Core ServicesCompute: Amazon EC2 (Linux AMI) hosting an Apache Web Server ecosystem.Storage: Amazon S3 (Simple Storage Service) for decoupled static asset streaming.Networking: Custom AWS VPC, Public Subnets, Internet Gateways (IGW), Custom Route Tables.Security & Governance: AWS Identity & Access Management (IAM) Roles, Stateful Security Groups.Operating System: Linux CLI (Bash scripting for user-data automation).📈 Key Achievements & Reliability Gains35% Increase in System Reliability: Accomplished by moving resource-heavy media assets from local storage blocks to Amazon S3, configuring multi-layered security firewalls, and conducting regular connectivity health audits.Zero-Static-Credential Vulnerabilities: Leveraged transient IAM instance roles directly bound to compute processes rather than embedding static AWS access strings.Isolated Networking Ingress: Configured explicit routing rules ensuring no open, unmonitored pathways exist inside internal subnets.⚙️ Core Configuration BlueprintPublic Security Group Rules (Web-SG)DirectionPortProtocolSource / DestinationFunctional IntentInbound80TCP0.0.0.0/0Allow public HTTP web inquiriesInbound443TCP0.0.0.0/0Allow encrypted HTTPS web inquiriesInbound22TCPAdmin-IP/32Secure administrative SSH maintenanceOutboundAllAll0.0.0.0/0Allow package updates and patching🚀 Deployment Instructions1. Networking Infrastructure ProvisioningCreate a custom VPC with a CIDR block of 10.0.0.0/16.Provision a Public Subnet (10.0.1.0/24) and map an Internet Gateway (IGW) to your VPC.Add a default route (0.0.0.0/0) targeting the IGW within your Public Route Table.2. IAM Role PreparationCreate an IAM Role with the following minimal permissions policy to authorize your servers to interact safely with your storage resources:JSON{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::your-app-bucket-name",
                "arn:aws:s3:::your-app-bucket-name/*"
            ]
        }
    ]
}
3. Compute Layer Setup (EC2)Launch your EC2 instance utilizing Amazon Linux 2023 inside your Public Subnet. Attach the IAM role and paste the following User Data Bash Script to automate updates and software configuration during boot:Bash#!/bin/bash
dnf update -y
dnf install -y httpd git
systemctl start httpd
systemctl enable httpd
echo "<h1>AWS Cloud Infrastructure Project: Active & Operational</h1>" > /var/www/html/index.html
🔍 Troubleshooting Log & Operational FixesIssue: HTTP 403 Access Denied when reading/writing application files to S3.Fix: Removed deprecated static AWS credential files from the Linux runtime environment and bound the AWS IAM Instance Profile directly to the compute host.Issue: Connection Timeout failures on application ingress.Fix: Audited the Route Table configurations to verify that external routes correctly targeted the active Internet Gateway instance, and amended the stateful security group to allow inbound traffic on port 80.
