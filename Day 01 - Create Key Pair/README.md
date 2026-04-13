# Day 01 - Create Key Pair

Part of the **KodeKloud 100 Days of Cloud (AWS) challenge**.

## Overview
This lab creates an Amazon EC2 key pair in the `us-east-1` Region.

The required values are:
- key pair name: `nautilus-kp`
- key pair type: `RSA`

## Task Requirements
- Create the resource only in `us-east-1`
- Use the exact key pair name `nautilus-kp`
- Use the key pair type `RSA`

## About Amazon EC2 Key Pairs
An Amazon EC2 key pair is a credential set used when connecting to an EC2 instance.

A key pair contains:
- a public key
- a private key

When a key pair is created through Amazon EC2:
- Amazon EC2 stores the public key
- the private key is returned to the user and must be saved securely

For EC2-created key pairs:
- `RSA` is supported for Linux and Windows instances
- `ED25519` is supported for Linux instances only

The private key file can be downloaded in:
- `.pem` format for OpenSSH
- `.ppk` format for PuTTY

## Objective
Create the required EC2 key pair with the correct name, type, and Region.

## Execution Steps
1. Open the AWS Management Console.
2. Select the `us-east-1` Region.
3. Open the **EC2** service.
4. In the left navigation pane, go to **Key Pairs** under **Network & Security**.
5. Click **Create key pair**.
6. Enter `nautilus-kp` as the key pair name.
7. Select `RSA` as the key pair type.
8. Choose the private key file format required by the client environment.
9. Create the key pair.

## Useful Technical Notes
- A key pair created in one AWS Region is created in that Region’s context, so using the correct Region matters for lab validation.
- Amazon EC2 creates either a 2048-bit RSA key pair or an ED25519 key pair.
- If a key pair with the same name already exists, the create operation fails.
- The private key is available only at creation time and must be stored securely.

## Validation
The task is considered complete when the EC2 **Key Pairs** page shows:
- key pair name: `nautilus-kp`
- key pair type: `RSA`
- Region: `us-east-1`

## Security Considerations
This repository should never include:
- AWS console sign-in URLs from lab sessions
- usernames or passwords
- temporary credentials
- `.pem` or `.ppk` private key files
- screenshots that expose sensitive account or credential details

Because the private key is returned only at creation time, it must be stored securely and never committed to a public repository.

## AWS CLI Equivalent

```bash
aws ec2 create-key-pair \
  --region us-east-1 \
  --key-name nautilus-kp \
  --key-type rsa
```

## Result
The EC2 key pair `nautilus-kp` was created successfully in the `us-east-1` Region using the `RSA` key type.

## References
- Amazon EC2 key pairs and EC2 instances
- Create a key pair for your Amazon EC2 instance
- AWS CLI `create-key-pair`
- EC2 API `CreateKeyPair`
