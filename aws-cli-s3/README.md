# AWS S3 CLI Project

## 📌 Project Overview

This project demonstrates how to install and configure the AWS Command Line Interface (AWS CLI) and use it to perform basic Amazon S3 operations.

The project includes:
- Installing AWS CLI
- Configuring AWS CLI with IAM credentials
- Creating an S3 bucket
- Uploading a file
- Listing buckets and objects
- Downloading a file
- Deleting objects
- Deleting the S3 bucket

---

## 🛠️ Technologies Used

- Amazon Web Services (AWS)
- Amazon S3
- AWS IAM
- AWS CLI
- Windows Command Prompt

---

## 📋 Prerequisites

- AWS Account
- IAM User with programmatic access
- AWS CLI installed
- AWS CLI configured

---

## Step 1: Verify AWS CLI Installation

```bash
aws --version
```

---

## Step 2: Configure AWS CLI

```bash
aws configure
```

Provide:

- AWS Access Key ID
- AWS Secret Access Key
- Region: ap-south-1
- Output Format: json

---

## Step 3: Verify Configuration

```bash
aws sts get-caller-identity
```

---

## Step 4: Create an S3 Bucket

```bash
aws s3 mb s3://your-bucket-name
```

---

## Step 5: List S3 Buckets

```bash
aws s3 ls
```

---

## Step 6: Create a Sample File

```cmd
echo Hello AWS CLI > hello.txt
```

---

## Step 7: Upload the File

```bash
aws s3 cp hello.txt s3://your-bucket-name/
```

---

## Step 8: Verify the Upload

```bash
aws s3 ls s3://your-bucket-name/
```

---

## Step 9: Download the File

```bash
aws s3 cp s3://your-bucket-name/hello.txt .
```

---

## Step 10: Delete the File from S3

```bash
aws s3 rm s3://your-bucket-name/hello.txt
```

---

## Step 11: Delete the S3 Bucket

```bash
aws s3 rb s3://your-bucket-name
```

---

## Skills Demonstrated

- AWS CLI Installation
- AWS CLI Configuration
- IAM Authentication
- Amazon S3 Bucket Management
- File Upload and Download
- AWS CLI Resource Management
- Resource Cleanup

---

## Project Structure

```
aws-s3-cli-project/
│── README.md
│── hello.txt
└── screenshots/
   ├── 01-aws-cli-version.png
   ├── 02-cli-configured.png
   ├── 03-create-bucket-cli.png
   ├── 04-list-buckets-cli.png
   ├── 05-upload-file-cli.png
   ├── 06-s3-bucket-console.png
   ├── 07-s3-object-in-bucket-console.png
   ├── 08-delete-file-and-bucket-cli.png
```

---

## Outcome

Successfully installed and configured AWS CLI, authenticated using IAM credentials, and managed Amazon S3 resources entirely through the command line by creating a bucket, uploading and downloading files, listing resources, and cleaning up all resources after completing the project.