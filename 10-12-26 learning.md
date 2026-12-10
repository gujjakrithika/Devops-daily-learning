Today's Learning:
---

## Topics Covered

### 1. AWS Identity and Access Management (IAM)
- Learned that IAM is used to control who can access AWS resources and what actions they can perform.
- Understood the difference between authentication (who you are) and authorization (what you can do).
- Learned that IAM is a global AWS service.
- Explored the importance of the AWS root user and why it should not be used for daily operations.
- Studied the Principle of Least Privilege and how it improves security.

### 2. IAM Users and Groups
- Learned that IAM users represent individuals or applications requiring AWS access.
- Understood how groups simplify permission management by assigning permissions to multiple users at once.
- Learned that a user can belong to multiple groups, but groups cannot contain other groups.

### 3. IAM Policies
- Learned that policies are JSON documents used to define permissions in AWS.
- Explored policy components such as Effect, Action, and Resource.
- Understood the difference between identity-based and resource-based policies.
- Learned that an explicit Deny always overrides an Allow.
- Studied managed policies and inline policies.

### 4. IAM Roles
- Learned that IAM roles provide temporary permissions instead of long-term credentials.
- Understood how roles are commonly used by AWS services such as EC2, Lambda, and ECS.
- Learned the difference between trust policies (who can assume the role) and permission policies (what the role can do).
- Explored cross-account access and service roles.

### 5. Amazon VPC Overview
- Learned that a VPC (Virtual Private Cloud) is a logically isolated network within AWS.
- Understood that a VPC is regional, while subnets belong to specific Availability Zones.
- Learned about default VPCs and custom VPCs.
- Explored key networking components such as subnets, route tables, internet gateways, and security controls.

### 6. CIDR Blocks
- Learned that CIDR (Classless Inter-Domain Routing) defines IP address ranges within a VPC.
- Practiced calculating IP ranges using CIDR notation.
- Understood common CIDR sizes such as /16, /24, and /28.
- Learned that smaller CIDR prefixes provide larger address ranges.
- Understood AWS subnet IP reservations and usable IP calculations.

## Key Takeaways
- IAM secures AWS by controlling identities and permissions.
- Users, groups, policies, and roles work together to manage access effectively.
- VPC provides network isolation for AWS resources.
- CIDR planning is important for designing scalable and non-overlapping networks.
- IAM Roles are preferred over storing access keys in applications.
