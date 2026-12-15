Today's Learning:
Dec 15, 2026
---

## Topics Covered

### 1. VPC Endpoints
- Learned how VPC endpoints provide private connectivity from a VPC to supported AWS services without requiring an Internet Gateway or NAT Gateway.
- **Gateway endpoints:** Used for Amazon S3 and DynamoDB; configured through VPC route tables.
- **Interface endpoints:** Create private Elastic Network Interfaces (ENIs) in selected subnets, use security groups, and provide connectivity through AWS PrivateLink.
- Compared endpoint types, their networking behavior, and typical use cases such as private EC2 access to S3 or Secrets Manager.

### 2. AWS PrivateLink
- Learned how PrivateLink lets applications privately consume supported services over AWS networking without exposing the service to the public internet.
- Understood the **service provider** and **service consumer** model.
- Reviewed how a provider can publish an application through a Network Load Balancer and endpoint service, while a consumer connects using an interface VPC endpoint.
- Compared PrivateLink with VPC Peering: PrivateLink exposes a specific service rather than general VPC-to-VPC connectivity and can work with overlapping VPC CIDRs.

### 3. Amazon EC2 Overview
- **EC2 basics:** Learned that Elastic Compute Cloud provides configurable virtual servers for running applications in AWS.
- **AMIs:** Understood Amazon Machine Images as templates used to launch instances, including operating system and optional software configuration.
- **Instance types:** Reviewed general-purpose, compute-optimized, memory-optimized, and storage-optimized families and how to choose based on workload needs.
- **Key pairs:** Learned how public/private keys can authenticate SSH connections to Linux instances and why private keys must be protected.
- **Networking and security:** Connected EC2 configuration to VPCs, subnets, private/public IP addresses, security groups, and routing.
- **Storage:** Compared persistent Amazon EBS volumes with temporary instance store storage.
- **Instance lifecycle:** Reviewed pending, running, stopping, stopped, shutting-down, and terminated states; understood stop versus terminate.
- **User data:** Learned how launch-time scripts can automate software installation and initial configuration.
- **Purchasing options:** Reviewed On-Demand, Savings Plans, Reserved Instances, Spot Instances, and Dedicated Hosts at a high level.
- **Shared responsibility:** Understood that AWS manages underlying infrastructure while customers manage guest OS updates, applications, permissions, and configuration.

## Practical Examples and Key Takeaways
- Private EC2 accessing S3: consider a **gateway VPC endpoint**.
- Private EC2 accessing Secrets Manager: consider an **interface VPC endpoint**.
- Sharing an application privately with customer VPCs: use **AWS PrivateLink** and an endpoint service.
- Deploying an application on EC2: choose an AMI and instance type, configure the VPC/subnet and security group, attach storage, then connect and deploy.
- **AMI = instance template; instance type = compute capacity; security group = traffic control; EBS = persistent block storage.**
- **Stopping** an EBS-backed EC2 instance allows a later restart; **terminating** it permanently removes the instance.
