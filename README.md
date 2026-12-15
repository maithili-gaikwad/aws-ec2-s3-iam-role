<img width="1073" height="208" alt="image" src="https://github.com/user-attachments/assets/3e59e44a-b23d-4986-b375-92be9ea5f239" /># Accessing a Private S3 Bucket from EC2 Using an IAM Role

A hands-on AWS project demonstrating how to securely connect an **Amazon EC2** instance (Amazon Linux 2023) to a private **Amazon S3** bucket using an **IAM Role**—without storing any AWS access keys on the server.

## Architecture

```mermaid
flowchart LR
    User["User (Browser)"] -- "EC2 Instance Connect (SSH)" --> EC2["Amazon EC2\n(Amazon Linux 2023)"]
    EC2 -- "Assumes via Instance Profile" --> IAM["IAM Role\n(AmazonS3FullAccess)"]
    IAM -. "Temporary Credentials (IMDS)" .-> EC2
    EC2 -- "aws s3 ls / cp (HTTPS)" --> S3["Private S3 Bucket\n(Block All Public Access)"]
```


## AWS Services Used

- **Amazon S3** — Private object storage bucket (`Block all public access` enabled)
- **AWS IAM** — Role & Instance Profile granting S3 permissions to EC2
- **Amazon EC2** — Amazon Linux 2023 virtual server (with AWS CLI pre-installed)
- **EC2 Instance Connect** — Browser-based SSH connection using temporary keys

## Steps Performed

### 1. Created a Private S3 Bucket
- Opened **S3** in the AWS Console (Region: `ap-south-1` / Asia Pacific Mumbai).
- Created a general-purpose bucket (`my-ec2-demo-bucket2026`).
- Kept **Block all public access** enabled so the bucket remains private.

### 2. Created an IAM Role for EC2
- Opened **IAM → Roles → Create role**.
- Selected **Trusted entity type:** `AWS service` and **Use case:** `EC2`.
- Attached the `AmazonS3FullAccess` permissions policy.
- Named and created the role (`EC2-S3-Access-Role`).

### 3. Launched an EC2 Instance with the IAM Role
- Opened **EC2 → Launch instance** in the same region (`ap-south-1`).
- Selected **Amazon Linux 2023** (Free tier eligible).
- Under **Advanced details → IAM instance profile**, attached `EC2-S3-Access-Role`.
- Launched the instance (`s3-test-ec2`).

### 4. Connected to EC2 and Accessed S3
- Connected to the running instance in the browser via **EC2 Instance Connect** as `ec2-user`.
- Verified S3 access directly with AWS CLI (no `aws configure` or static access keys required):

```bash
# List S3 buckets
aws s3 ls

# Create a test file and upload it to S3
echo "Hello from EC2!" > test.txt
aws s3 cp test.txt s3://my-ec2-demo-bucket2026/

# Verify the file exists in the bucket
aws s3 ls s3://my-ec2-demo-bucket2026/

# Download the file back from S3 and read its contents
aws s3 cp s3://my-ec2-demo-bucket2026/test.txt downloaded.txt
cat downloaded.txt
```

### Verified Terminal Output

```text
[ec2-user@ip-172-31-5-101 ~]$ aws s3 ls
2026-12-15 04:35:23 my-ec2-demo-bucket2026
[ec2-user@ip-172-31-5-101 ~]$ echo "Hello from EC2!" > test.txt
[ec2-user@ip-172-31-5-101 ~]$ aws s3 cp test.txt s3://my-ec2-demo-bucket2026/
upload: ./test.txt to s3://my-ec2-demo-bucket2026/test.txt
[ec2-user@ip-172-31-5-101 ~]$ aws s3 ls s3://my-ec2-demo-bucket2026/
2026-12-15 04:58:13         16 test.txt
[ec2-user@ip-172-31-5-101 ~]$ aws s3 cp s3://my-ec2-demo-bucket2026/test.txt downloaded.txt
download: s3://my-ec2-demo-bucket2026/test.txt to ./downloaded.txt
[ec2-user@ip-172-31-5-101 ~]$ cat downloaded.txt
Hello from EC2!
```
![EC2 S3 Terminal Output](terminal-output.png)

## Key Takeaway

By attaching an **IAM Role** to the EC2 instance, the AWS CLI automatically fetches short-lived, auto-rotating credentials from EC2's Instance Metadata Service (IMDS). This keeps the S3 bucket completely private while avoiding hardcoded AWS access keys on the server.
