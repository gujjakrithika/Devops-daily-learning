Today's Learning:
Dec 14, 2026
---

## Topics Covered

### 1. VPC Subnets
- Learned how a VPC CIDR block is divided into smaller subnet CIDR ranges.
- Understood public and private subnets: a public subnet has a route to an Internet Gateway; a private subnet has no direct route to one.
- Learned that a subnet belongs to one Availability Zone, while a VPC spans a Region.
- Reviewed AWS's five reserved IPv4 addresses per subnet (for example, a /24 has 251 usable addresses).

### 2. VPC Routing
- Learned how route tables direct traffic using destination CIDRs and targets.
- Understood the `local` route for VPC traffic and `0.0.0.0/0` as the default IPv4 route.
- Reviewed main versus custom route tables and subnet associations.
- Compared public subnet routing to an Internet Gateway with private subnet routing through a NAT Gateway.

### 3. Network ACLs (NACLs)
- Learned that NACLs filter inbound and outbound traffic at the subnet level.
- Understood that NACLs are **stateless**, so return traffic needs its own rules.
- Reviewed numbered rules, first-match evaluation, and explicit Allow/Deny actions.
- Compared the default NACL with a newly created custom NACL.

### 4. Security Groups
- Learned that security groups control traffic at the resource/network-interface level.
- Understood that security groups are **stateful** and allow response traffic for permitted connections.
- Reviewed inbound/outbound rules, ports, protocols, and source IP ranges.
- Compared security groups (Allow-only) with NACLs (Allow and Deny).

### 5. VPC Peering
- Learned how two VPCs communicate privately using a peering connection.
- Reviewed requester/acceptor roles and the need to update route tables and security rules on both sides.
- Understood that peering can work across accounts and Regions, but **does not support transitive routing or overlapping CIDR blocks**.

### 6. Network Gateways
- **Internet Gateway (IGW):** Enables internet connectivity for properly configured public resources; requires appropriate routes, addressing, and security rules.
- **NAT Gateway:** Lets private subnet resources initiate outbound connections. Reviewed public NAT Gateway placement, Elastic IPs, routes, and NAT Gateway versus NAT Instance.
- **Virtual Private Gateway (VGW):** AWS-side gateway for hybrid connectivity, commonly through Site-to-Site VPN.
- **Customer Gateway (CGW):** AWS representation of the customer-side VPN router, firewall, or appliance.
- **Transit Gateway (TGW):** Central hub for connecting multiple VPCs and external networks using attachments and route tables; compared it with VPC Peering.

## Key Takeaways
- **Routing** determines where traffic goes; **NACLs and security groups** control which traffic is permitted.
- **Security Group = stateful, resource level, Allow only.** **NACL = stateless, subnet level, Allow/Deny.**
- **VPC Peering = direct VPC-to-VPC connection, non-transitive.** **Transit Gateway = central hub for many networks.**
- **IGW = public internet path.** **Public NAT Gateway = outbound internet path for private subnet resources.**
- **VGW = AWS side of VPN.** **CGW = customer side of VPN.**
