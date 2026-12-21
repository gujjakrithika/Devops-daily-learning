Today's Learning:

# AWS Learning Log - 21 December 2026

## 1. EC2 Networking and Performance Scenarios

- **Elastic Network Interface (ENI):** Learned that an ENI acts like a virtual network card for EC2. It holds networking details such as private IP addresses and security groups, and secondary ENIs can be moved between compatible instances in the same Availability Zone.
- **Elastic IP (EIP):** Understood how a static public IPv4 address helps keep a consistent address even when an instance is stopped and started.
- **Dual-home EC2:** Learned how an instance can use multiple ENIs to separate network traffic or connect to different subnets in the same VPC.
- **Placement Groups:** Compared **Cluster** (low latency and high throughput), **Spread** (separate underlying hardware), and **Partition** (fault isolation for distributed workloads).
- **AWS Outposts:** Understood how AWS infrastructure can be deployed on-premises for workloads needing local processing or low latency.
- **Enhanced Networking:** Learned how technologies such as ENA improve EC2 network throughput and reduce latency and CPU overhead.

## 2. EC2 Price Optimizations

- **On-Demand:** Pay for compute usage without a long-term commitment.
- **Reserved Instances:** Discounts for predictable usage with a 1-year or 3-year commitment.
- **Capacity Reservations:** Reserve EC2 capacity in a particular Availability Zone; this is different from receiving a pricing discount.
- **Savings Plans:** Commit to a certain hourly spend for 1 or 3 years. Covered Compute, EC2 Instance, and SageMaker Savings Plans.
- **Dedicated Hosts and Dedicated Instances:** Learned the difference between having control over a dedicated physical server and running instances on single-tenant hardware.
- **Spot Instances:** Use spare EC2 capacity at lower prices, with the risk of interruption. Useful for batch jobs and fault-tolerant workloads.

## 3. Network Storage and Elastic File Systems

- **Amazon EFS:** Learned that EFS provides managed NFS-based shared file storage, allowing multiple Linux EC2 instances to access the same files. Regional EFS can span multiple Availability Zones and scales automatically.
- **EFS Performance:** Covered throughput, latency, and performance modes, including General Purpose and the older Max I/O mode.
- **EFS Storage Classes:** Compared Standard, Infrequent Access, and Archive, and learned how lifecycle policies help lower storage costs.
- **Mounting EFS:** Understood the role of mount targets, security groups, and NFS traffic on TCP port 2049.
- **Amazon FSx:** Learned the main use cases of FSx for Windows File Server, Lustre, NetApp ONTAP, and OpenZFS.

## 4. Amazon S3 Basics

- **Amazon S3:** Learned that S3 is scalable object storage for files such as images, documents, videos, logs, and backups.
- **Buckets and Objects:** A bucket stores objects; each object has data, a key, and metadata.
- **Object Keys and Prefixes:** Understood how keys uniquely identify objects within a bucket and how prefixes help organize them.
- **Durability and Security:** Covered S3's high durability, private-by-default access, and permission controls.
- **Multipart Upload:** Learned how large objects can be uploaded in separate parts, making retries easier if one part fails. Multipart upload is required for objects larger than 5 GB.

## Key Takeaways

- **EBS** is block storage for EC2, **EFS** is shared file storage, and **S3** is object storage.
- EC2 placement groups are chosen based on performance or fault-isolation requirements.
- EC2 pricing options depend on whether a workload is predictable, flexible, interruptible, or requires dedicated hardware.
- EFS is useful when multiple instances need shared files, while FSx offers specialized file systems.
- S3 buckets, object keys, prefixes, and multipart uploads are the foundation for working with S3 objects.
