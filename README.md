# 100 Days of Cloud (AWS) | KodeKloud Challenge

An independent public repository documenting hands-on AWS labs completed as part of the **KodeKloud 100 Days of Cloud (AWS) challenge**.

This repository is organized as one folder per lab. Each lab contains its own `README.md` with:
- task requirements
- execution steps
- AWS concepts
- validation notes
- security considerations
- CLI equivalents when relevant
- references

## Challenge Source

This project is based on the **KodeKloud 100 Days of Cloud (AWS) challenge**.

It is an independent documentation repository created to present the labs in a clean, structured, and public-friendly way.

This is **not** an official KodeKloud repository.

## Repository Structure

Each lab has its own folder and its own `README.md`.

Example:

```text
Day 01 - Create Key Pair/
└── README.md
```

## Public Repository Rules

This repository never stores:
- AWS usernames or passwords
- temporary lab credentials
- access keys or secret keys
- private keys such as `.pem` or `.ppk`
- copied secrets from lab sessions
- unsafe screenshots

## Documentation Standard

Each lab README follows the same structure:
- Overview
- Task Requirements
- Service Overview
- Objective
- Execution Steps
- Useful Technical Notes
- Validation
- Security Considerations
- AWS CLI Equivalent
- Result
- References

## Repository Index by Category

### EC2 Fundamentals
- [Day 01 - Create Key Pair](./Day%2001%20-%20Create%20Key%20Pair/README.md)
- [Day 02 - Create Security Group](./Day%2002%20-%20Create%20Security%20Group/README.md)
- [Day 03 - Create Subnet](./Day%2003%20-%20Create%20Subnet/README.md)
- [Day 05 - Create GP3 Volume](./Day%2005%20-%20Create%20GP3%20Volume/README.md)
- [Day 06 - Launch EC2 Instance](./Day%2006%20-%20Launch%20EC2%20Instance/README.md)
- [Day 07 - Change EC2 Instance Type](./Day%2007%20-%20Change%20EC2%20Instance%20Type/README.md)
- [Day 08 - Enable Stop Protection](./Day%2008%20-%20Enable%20Stop%20Protection/README.md)
- [Day 09 - Enable Termination Protection](./Day%2009%20-%20Enable%20Termination%20Protection/README.md)
- [Day 10 - Attach Elastic IP](./Day%2010%20-%20Attach%20Elastic%20IP/README.md)
- [Day 11 - Attach Elastic Network Interface](./Day%2011%20-%20Attach%20Elastic%20Network%20Interface/README.md)
- [Day 12 - Attach Volume to EC2](./Day%2012%20-%20Attach%20Volume%20to%20EC2/README.md)
- [Day 13 - Create AMI from EC2](./Day%2013%20-%20Create%20AMI%20from%20EC2/README.md)
- [Day 14 - Terminate EC2 Instance](./Day%2014%20-%20Terminate%20EC2%20Instance/README.md)
- [Day 15 - Create Volume Snapshot](./Day%2015%20-%20Create%20Volume%20Snapshot/README.md)
- [Day 26 - EC2 as Web Server with Nginx](./Day%2026%20-%20EC2%20as%20Web%20Server%20with%20Nginx/README.md)
- [Day 50 - Expand EC2 Instance Storage](./Day%2050%20-%20Expand%20EC2%20Instance%20Storage/README.md)

### IAM
- [Day 16 - Create IAM User](./Day%2016%20-%20Create%20IAM%20User/README.md)
- [Day 17 - Create IAM Group](./Day%2017%20-%20Create%20IAM%20Group/README.md)
- [Day 18 - Create Read-Only IAM Policy for EC2](./Day%2018%20-%20Create%20Read-Only%20IAM%20Policy%20for%20EC2/README.md)
- [Day 19 - Attach IAM Policy to IAM User](./Day%2019%20-%20Attach%20IAM%20Policy%20to%20IAM%20User/README.md)
- [Day 20 - Create IAM Role for EC2](./Day%2020%20-%20Create%20IAM%20Role%20for%20EC2/README.md)
- [Day 37 - EC2 Access with S3 Role Permissions](./Day%2037%20-%20EC2%20Access%20with%20S3%20Role%20Permissions/README.md)

### Networking & VPC
- [Day 21 - EC2 + Elastic IP for App Hosting](./Day%2021%20-%20EC2%20%2B%20Elastic%20IP%20for%20App%20Hosting/README.md)
- [Day 22 - Secure SSH Access to EC2](./Day%2022%20-%20Secure%20SSH%20Access%20to%20EC2/README.md)
- [Day 24 - Setup Application Load Balancer](./Day%2024%20-%20Setup%20Application%20Load%20Balancer/README.md)
- [Day 27 - Public VPC with EC2 for Internet Access](./Day%2027%20-%20Public%20VPC%20with%20EC2%20for%20Internet%20Access/README.md)
- [Day 29 - VPC Peering](./Day%2029%20-%20VPC%20Peering/README.md)
- [Day 30 - NAT Instance for Private EC2](./Day%2030%20-%20NAT%20Instance%20for%20Private%20EC2/README.md)
- [Day 36 - Load Balancing EC2 with ALB](./Day%2036%20-%20Load%20Balancing%20EC2%20with%20ALB/README.md)
- [Day 45 - NAT Gateway for Private VPC](./Day%2045%20-%20NAT%20Gateway%20for%20Private%20VPC/README.md)
- [Day 49 - Centralized Audit Logging + VPC Peering](./Day%2049%20-%20Centralized%20Audit%20Logging%20%2B%20VPC%20Peering/README.md)

### S3 & Storage
- [Day 04 - Enable Versioning for S3 Bucket](./Day%2004%20-%20Enable%20Versioning%20for%20S3%20Bucket/README.md)
- [Day 23 - S3 Data Migration via AWS CLI](./Day%2023%20-%20S3%20Data%20Migration%20via%20AWS%20CLI/README.md)
- [Day 39 - Host Static Website on S3](./Day%2039%20-%20Host%20Static%20Website%20on%20S3/README.md)

### Databases
- [Day 31 - Private RDS Instance](./Day%2031%20-%20Private%20RDS%20Instance/README.md)
- [Day 32 - RDS Snapshot & Restore](./Day%2032%20-%20RDS%20Snapshot%20%26%20Restore/README.md)
- [Day 42 - NoSQL Database with DynamoDB](./Day%2042%20-%20NoSQL%20Database%20with%20DynamoDB/README.md)

### Containers
- [Day 28 - Create Private ECR Repository](./Day%2028%20-%20Create%20Private%20ECR%20Repository/README.md)
- [Day 38 - Deploy Containerized App on ECS](./Day%2038%20-%20Deploy%20Containerized%20App%20on%20ECS/README.md)
- [Day 43 - Kubernetes Cluster with EKS](./Day%2043%20-%20Kubernetes%20Cluster%20with%20EKS/README.md)

### Serverless
- [Day 33 - Create Lambda Function](./Day%2033%20-%20Create%20Lambda%20Function/README.md)
- [Day 34 - Create Lambda via CLI](./Day%2034%20-%20Create%20Lambda%20via%20CLI/README.md)
- [Day 46 - Event-Driven: S3 + Lambda](./Day%2046%20-%20Event-Driven%20S3%20%2B%20Lambda/README.md)

### Monitoring
- [Day 25 - EC2 + CloudWatch Alarm](./Day%2025%20-%20EC2%20%2B%20CloudWatch%20Alarm/README.md)

### Security
- [Day 41 - Securing Data with AWS KMS](./Day%2041%20-%20Securing%20Data%20with%20AWS%20KMS/README.md)

### Auto Scaling
- [Day 44 - Auto Scaling for High Availability](./Day%2044%20-%20Auto%20Scaling%20for%20High%20Availability/README.md)

### Messaging
- [Day 47 - SQS + SNS Messaging](./Day%2047%20-%20SQS%20%2B%20SNS%20Messaging/README.md)

### Infrastructure as Code
- [Day 48 - IaC with CloudFormation](./Day%2048%20-%20IaC%20with%20CloudFormation/README.md)

### Troubleshooting / Multi-Service
- [Day 35 - Deploy & Manage App on AWS](./Day%2035%20-%20Deploy%20%26%20Manage%20App%20on%20AWS/README.md)
- [Day 40 - Troubleshoot EC2 Internet Access](./Day%2040%20-%20Troubleshoot%20EC2%20Internet%20Access/README.md)

## Commit Convention

One lab should map to one clean commit.

Examples:
- `lab(day-01): create EC2 key pair — nautilus-kp, RSA`
- `lab(day-02): create security group — required inbound rules`
- `lab(day-03): create subnet — VPC, AZ, CIDR`

## Final Note

This repository is being built as a serious cloud learning journal, not just a collection of answers.
