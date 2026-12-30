# AWS Learning Log - Dec 30, 2026

Today's Learning:

- **Hybrid DNS:** Learned how DNS resolution works between AWS and on-premises environments, especially during cloud migrations.
- **Route 53 Resolver:** Understood how AWS resources resolve DNS names using the built-in VPC DNS resolver.
- **Inbound Resolver Endpoint:** Allows on-premises resources to resolve private DNS names hosted in AWS.
- **Outbound Resolver Endpoint:** Allows AWS resources to resolve DNS names hosted on on-premises DNS servers.
- **Resolver Rules:** Define where DNS queries should be forwarded based on domain names.
- **Resolver DNS Firewall:** Helps filter DNS queries by allowing, blocking, or alerting on specific domains.

## 2. Advanced VPC: Virtual Private Networks (VPNs)

- **VPN:** Learned how encrypted connections protect communication between networks.
- **Site-to-Site VPN:** Connects an on-premises network to AWS using encrypted IPsec tunnels.
- **Customer Gateway (CGW):** Represents the customer-side VPN device or configuration.
- **Virtual Private Gateway (VGW):** AWS-side gateway used for VPN connectivity to a VPC.
- **AWS Client VPN:** Allows individual users to securely access AWS resources remotely.
- **AWS VPN CloudHub:** Connects multiple office networks through AWS Site-to-Site VPN connections.
- **Third-party VPN:** Learned how VPN software can be deployed on EC2 and why source/destination checks may need to be disabled.

## 3. AWS Direct Connect

- Learned how AWS Direct Connect provides dedicated network connectivity between on-premises infrastructure and AWS.
- Compared Direct Connect with Site-to-Site VPN.
- Understood that Direct Connect provides private connectivity but does not encrypt traffic by default.

### Direct Connect Connection Types

- **Dedicated Connection:** A physical connection dedicated to one customer.
- **Hosted Connection:** A connection provisioned through an AWS Direct Connect Partner.

## 4. Direct Connect Gateways

- Learned how Direct Connect Gateways simplify connectivity between on-premises networks and multiple AWS VPCs.
- Supports connectivity to VPCs across different AWS Regions through supported gateway associations.
- Helps centralize hybrid network connectivity management.

## 5. VPN over Direct Connect

- Learned how a Site-to-Site VPN can be established over Direct Connect to encrypt network traffic.
- Combines dedicated connectivity with IPsec encryption.
- Useful for applications requiring both predictable connectivity and secure communication.

## 6. AWS Transit Gateway

- **Transit Gateway:** Learned how it acts as a central networking hub connecting multiple VPCs and on-premises networks.
- **Transit Gateway Attachments:** Connect VPCs, VPNs, and other supported networks to the Transit Gateway.
- **Transit Gateway Route Tables:** Control how traffic is routed between connected networks.
- Compared Transit Gateway with VPC Peering and understood how it simplifies connectivity in larger environments.

## Key Takeaways

- Route 53 Resolver supports DNS resolution between AWS and on-premises environments.
- Inbound endpoints handle DNS queries entering AWS, while outbound endpoints forward queries to external DNS servers.
- VPNs provide encrypted connectivity for networks and remote users.
- Site-to-Site VPN connects networks, while Client VPN connects individual users.
- Direct Connect provides dedicated connectivity without encryption by default.
- Direct Connect Gateways simplify connectivity to multiple AWS networks.
- VPN over Direct Connect combines dedicated connectivity with encryption.
- Transit Gateway centralizes routing between multiple VPCs and on-premises networks.
