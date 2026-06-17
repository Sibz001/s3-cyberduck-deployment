# S3 Bucket Deployment for CyberDuck Access

## Overview
This project documents the deployment and configuration of Amazon S3 buckets to enable secure file storage and access via CyberDuck, an S3-compatible client. Users can connect to S3 directly through CyberDuck for file uploads, downloads, and management.

---

## Architecture

```
┌──────────────┐     HTTPS/S3      ┌─────────────────────┐
│   CyberDuck  │──────────────────►│   Amazon S3 Bucket  │
│   (Client)   │                   │                     │
│              │◄──────────────────│  IAM User + Policy  │
└──────────────┘   Authenticated   └─────────────────────┘
                   Access Keys
```

---

## What Was Done

### 1. S3 Bucket Creation
- Created S3 bucket with appropriate region selection
- Configured bucket naming and versioning settings
- Set default encryption (SSE-S3)

### 2. IAM User & Access Policy
Created a dedicated IAM user for CyberDuck access with a least-privilege policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::your-bucket-name",
        "arn:aws:s3:::your-bucket-name/*"
      ]
    }
  ]
}
```

### 3. Bucket Policy
Applied bucket policy to control access:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_ID:user/cyberduck-user"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::your-bucket-name",
        "arn:aws:s3:::your-bucket-name/*"
      ]
    }
  ]
}
```

### 4. CyberDuck Configuration
- Generated IAM Access Key ID and Secret Access Key
- Configured CyberDuck with S3 connection profile
- Tested upload, download, and folder management

---

## Technologies Used
- Amazon S3
- AWS IAM (Users, Policies)
- S3 Bucket Policies
- CyberDuck (S3 client)
- SSE-S3 Encryption

---

## Key Outcomes
- Secure, authenticated S3 access via CyberDuck
- Least-privilege IAM policy applied
- Encrypted storage with server-side encryption
- Enabled non-technical users to access cloud storage via a familiar interface
