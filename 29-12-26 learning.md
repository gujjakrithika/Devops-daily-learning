# AWS Learning Log - Dec 29, 2026

Today's Topics:

## 1. S3 Client-Side Encryption

- Learned how client-side encryption protects data before uploading it to Amazon S3.
- Unlike server-side encryption, the application handles encryption and decryption.
- Useful when organizations need greater control over sensitive data.

## 2. S3 Bucket Keys

- Learned how S3 Bucket Keys reduce AWS KMS request costs when using SSE-KMS.
- Can reduce KMS request costs by up to 99%.
- Useful for buckets containing large numbers of encrypted objects.

## 3. S3 MFA Delete

- Understood how MFA Delete adds an extra authentication requirement for permanently deleting object versions.
- Requires S3 Versioning to be enabled.
- Helps prevent accidental or unauthorized permanent deletion of important data.

## 4. S3 Server Access Logging

- Learned how S3 Access Logs record requests made to S3 buckets.
- Logs contain information such as request time, requester, operation, and response status.
- Useful for auditing, troubleshooting, and security investigations.

## 5. S3 Presigned URLs

- Learned how presigned URLs provide temporary access to private S3 objects.
- Can be used for uploading and downloading files.
- Access depends on the URL's expiration and the permissions of the identity generating it.

## 6. S3 Object Lambda

- Learned how S3 Object Lambda transforms object data before returning it to an application.
- Uses AWS Lambda functions to modify responses without changing the original stored object.
- Useful for filtering sensitive information, formatting data, and processing object content.
- Understood that this is a legacy feature unavailable to new AWS customers.

## 7. Amazon Route 53 Overview

- Learned that Amazon Route 53 is AWS's managed DNS service.
- DNS translates domain names into IP addresses.
- Route 53 supports domain registration, DNS management, traffic routing, and health checks.

## 8. Route 53 Hosted Zones

- **Public Hosted Zone:** Manages DNS records accessible through public DNS.
- **Private Hosted Zone:** Provides DNS resolution within associated VPCs.
- Understood that hosted zones contain the DNS records for a domain.

## 9. Route 53 DNS Records

Learned about the different DNS record types and their purposes.

- **A Record:** Maps a domain name to an IPv4 address.
- **AAAA Record:** Maps a domain name to an IPv6 address.
- **CNAME Record:** Maps one domain name to another.
- **Alias Record:** Routes traffic to supported AWS resources.
- **MX Record:** Used for email routing.
- **TXT Record:** Stores text information for verification and other purposes.
- **NS Record:** Identifies authoritative nameservers.
- **SOA Record:** Contains administrative information about a DNS zone.
- **TTL:** Determines how long DNS responses can be cached.

## 10. Route 53 Routing Policies

Learned how Route 53 uses routing policies to determine which DNS responses are returned.

- **Simple Routing:** Basic DNS routing.
- **Weighted Routing:** Distributes responses based on assigned weights.
- **Latency-Based Routing:** Routes users toward the Region with the lowest measured latency.
- **Failover Routing:** Switches to a secondary resource when the primary becomes unhealthy.
- **Geolocation Routing:** Routes based on the user's geographic location.
- **Geoproximity Routing:** Routes based on geographic proximity with adjustable bias.
- **Multivalue Answer Routing:** Returns multiple healthy IP addresses.

## 11. Route 53 Health Checks

- Learned how Route 53 monitors the health of application endpoints.
- Supports HTTP, HTTPS, and TCP health checks.
- Can use CloudWatch alarms and calculated health checks.
- Health-check results can influence DNS routing decisions.
- Useful for improving availability and supporting disaster recovery.

## Key Takeaways

- Client-side encryption protects data before it reaches S3.
- S3 Bucket Keys help optimize SSE-KMS encryption costs.
- MFA Delete adds protection against permanent object-version deletion.
- S3 Access Logs help monitor and investigate bucket requests.
- Presigned URLs provide temporary access to private objects.
- S3 Object Lambda can transform object responses without modifying the original data.
- Route 53 provides DNS management and traffic routing for applications.
- Public and private hosted zones serve different DNS resolution needs.
- DNS records map domain names to IP addresses, services, and other information.
- Routing policies help direct users based on weights, latency, geography, and resource health.
- Route 53 Health Checks help detect unhealthy endpoints and support failover.
