Today's Learning:
---

# AWS Learning Log - 16 December 2026

## Topics Covered

### 1. Amazon Elastic Block Store (EBS)
- Learned that EBS provides persistent, network-attached block storage for EC2 instances.
- Understood root volumes, additional data volumes, and AZ-specific storage.
- Explored EBS volume types:
  - gp2/gp3: General-purpose SSD
  - io1/io2: Provisioned IOPS SSD
  - st1: Throughput Optimized HDD
  - sc1: Cold HDD
- Understood IOPS and throughput and their importance in storage performance.

### 2. EBS Encryption and Snapshots
- Learned how AWS KMS is used to encrypt EBS volumes and snapshots.
- Understood that EBS snapshots provide incremental, point-in-time backups.
- Explored creating volumes, taking snapshots, and copying snapshots across Regions.
- Learned how to create an encrypted volume from an unencrypted snapshot.

### 3. EC2 Instance Store
- Learned that Instance Store provides temporary block storage physically attached to the EC2 host.
- Understood that data survives a reboot but is lost when an instance is stopped, hibernated, or terminated.
- Compared EBS and Instance Store based on persistence, performance, and use cases.
- Learned that Instance Store is suitable for caches, buffers, and temporary files.

### 4. EC2 Security Features
- Learned how Bastion Hosts provide controlled access to EC2 instances in private subnets.
- Understood SSH (port 22) for Linux and RDP (port 3389) for Windows.
- Explored EC2 Instance Connect, which uses temporary SSH public keys for authentication.
- Learned how security groups and IAM permissions help control instance access.

### 5. AWS Systems Manager Session Manager
- Learned how Session Manager provides secure access to EC2 instances without opening inbound SSH or RDP ports.
- Understood the role of SSM Agent and IAM permissions.
- Explored connecting to EC2 through the AWS Console and CLI.
- Compared Session Manager with traditional Bastion Host access.

### 6. Instance Metadata Service (IMDSv2)
- Learned how IMDS provides information such as instance ID, instance type, private IP, and Availability Zone.
- Understood the difference between IMDSv1 and IMDSv2.
- Learned that IMDSv2 uses temporary session tokens for improved security.
- Explored retrieving instance metadata using curl commands.
- Understood the importance of IMDSv2 in protecting instance metadata and temporary IAM credentials.

## Key Takeaways
- EBS provides persistent storage, while Instance Store is temporary.
- EBS snapshots help with backup, recovery, and data migration.
- Bastion Hosts, SSH, RDP, and EC2 Instance Connect provide different methods of accessing EC2.
- Session Manager enables secure instance management without inbound SSH access.
- IMDSv2 provides token-based access to EC2 instance metadata.
