Today's Learning:
---
# AWS Learning Log — VPC, EC2, NAT Gateway & EBS

**Date:** December 17, 2026  

---

## 1. Custom VPC & Subnetting

* **VPC Created:** `practice-vpc` with CIDR block `10.0.0.0/16` (65,536 total IPs).

* **Subnets Created (Multi-AZ):**

  * `public-subnet-1` (`10.0.1.0/24` — 256 total IPs, 251 usable after AWS reserves 5 IPs) in AZ-1 (`us-east-1a`), with **Auto-assign public IPv4** enabled.

  * `private-subnet-1` (`10.0.2.0/24` — 251 usable IPs) in AZ-2 (`us-east-1b`) for High Availability.

* **Key Takeaways:**

  * Subnet CIDRs must be non-overlapping subsets of the VPC CIDR.

  * Avoid overlapping CIDRs across separate VPCs to prevent routing conflicts during VPC Peering or Transit Gateway connections.

---

## 2. Internet Gateway & Public Routing

* **Internet Gateway (IGW):** Created `practice-igw` and attached it to `practice-vpc`.

* **Public Route Table (`public-rt`):**

  * Added route `0.0.0.0/0` $\rightarrow$ `practice-igw` (local VPC traffic `10.0.0.0/16` uses the `local` route via Longest Prefix Match).

  * Explicitly associated `public-rt` with `public-subnet-1`.

* **Key Takeaway:** A subnet is "public" because its route table has a route to an Internet Gateway, not merely because of its name or public IP setting.

---

## 3. VPC Security (Security Groups & NACLs)

* **Public Security Group (`public-sg`):**

  * Inbound: SSH (`22`) restricted to `My IP`; HTTP (`80`) open to `0.0.0.0/0`.

  * Outbound: All traffic (`0.0.0.0/0`).

* **Private Security Group (`private-sg`):**

  * Inbound: SSH (`22`) and All ICMP-IPv4 allowed **only** from `public-sg` (Security Group chaining).

* **Network ACL (NACL):** Verified default VPC NACL rules.

* **Key Takeaway:** Security Groups are **stateful** instance-level firewalls (Allow rules only), whereas NACLs are **stateless** subnet-level firewalls (support both Allow and Deny rules; require explicit inbound + outbound rules).

---

## 4. EC2 Compute, AMIs & Connectivity Testing

* **Key Pair:** Created `practice-key` (`.pem`).

* **Public Instance (`public-ec2`):**

  * AMI: Amazon Linux 2023 | Instance Type: `t2.micro` | Subnet: `public-subnet-1` | SG: `public-sg`.

  * Bootstrapped Apache (`httpd`) via **User Data** script:

    ```bash

    #!/bin/bash

    dnf update -y

    dnf install -y httpd

    systemctl start httpd

    systemctl enable httpd

    echo "<h1>Hello from Public EC2!</h1>" > /var/www/html/index.html

    ```

* **Private Instance (`private-ec2`):**

  * AMI: Amazon Linux 2023 | Instance Type: `t2.micro` | Subnet: `private-subnet-1` (no public IP) | SG: `private-sg`.

* **Verification:**

  * Verified web server via browser at `http://<PUBLIC-EC2-PUBLIC-IP>`.

  * Connected via SSH (`ssh -i practice-key.pem ec2-user@<PUBLIC-IP>`) and verified private VPC routing using `ping -c 4 <PRIVATE-EC2-PRIVATE-IP>`.

* **Key Takeaway:** Every EC2 instance requires an **AMI** to provide the OS, boot configuration, and root volume mapping. Custom AMIs ("Golden Images") speed up boot times compared to User Data scripts.

---

## 5. NAT Gateway & Private Outbound Routing

* **NAT Gateway (`practice-nat-gw`):**

  * Deployed in **Zonal** mode inside **`public-subnet-1`** with an allocated **Elastic IP**.

* **Private Route Table (`private-rt`):**

  * Added route `0.0.0.0/0` $\rightarrow$ `practice-nat-gw`.

  * Associated `private-rt` with `private-subnet-1`.

* **Key Takeaway:** A NAT Gateway allows instances in a private subnet to initiate outbound internet requests (for OS/package updates) while blocking unsolicited inbound internet connections.

---

## 6. EBS Volumes & Snapshots

* **EBS Volume (`practice-data-vol`):**

  * Created a `5 GiB` `gp3` volume in the **same Availability Zone** as `public-ec2` (`us-east-1a`) and attached it (`/dev/xvdf`).

  * Formatted, mounted, and persisted across reboots inside Linux:

    ```bash

    lsblk

    sudo mkfs -t xfs /dev/xvdf

    sudo mkdir /mnt/data

    sudo mount /dev/xvdf /mnt/data

    df -h

    # Persist mount via UUID in /etc/fstab

    sudo blkid /dev/xvdf

    echo "UUID=<VOLUME-UUID>  /mnt/data  xfs  defaults,nofail  0  2" | sudo tee -a /etc/fstab

    sudo mount -a

    ```

* **EBS Snapshot (`practice-snap`):**

  * Created a point-in-time incremental snapshot of `practice-data-vol` (stored durably in S3 by AWS).

  * Learned how to restore a snapshot into a **different Availability Zone** without reformatting (`mkfs`), preserving the filesystem and data.
 
