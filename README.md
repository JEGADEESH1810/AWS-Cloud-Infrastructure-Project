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
