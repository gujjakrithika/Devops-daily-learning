# AWS Learning Log - Dec 31, 2026

Today's Learning:

Today, I continued learning advanced AWS VPC networking concepts, focusing on network security, traffic monitoring, troubleshooting, and IPv6 connectivity.

The topics covered include:
1. Blocking Bad IPs Using NACLs
2. Logging VPC Traffic with VPC Flow Logs
3. Setting Up VPC Flow Logs
4. Capturing Traffic with VPC Traffic Mirroring
5. IPv6 Egress-Only Internet Gateways

---

## 1. Blocking Bad IPs Quickly Using NACLs

Learned how Network Access Control Lists (NACLs) can be used to quickly block unwanted or malicious IP addresses from accessing resources inside a subnet.

### Key Concepts

- A NACL acts as a firewall at the subnet level.
- It controls inbound and outbound network traffic.
- NACLs support both Allow and Deny rules.
- NACLs are stateless, meaning inbound and outbound traffic must be evaluated separately.
- Rules are processed in ascending order based on rule numbers.
- The first matching rule determines whether traffic is allowed or denied.

### Example

Suppose multiple EC2 instances are running inside a public subnet, and an unwanted IP address is repeatedly sending requests.

Instead of modifying the security group of every EC2 instance, a Deny rule can be added to the subnet's NACL.

Example configuration:

- Rule Number: 100
- Type: All Traffic
- Source: 203.0.113.50/32
- Action: DENY

This blocks matching inbound traffic from the specified IP address before it reaches the EC2 instances.

### Security Groups vs NACLs

| Security Groups | NACLs |
|---|---|
| Operate at the ENI level | Operate at the subnet level |
| Support Allow rules | Support Allow and Deny rules |
| Stateful | Stateless |
| Evaluate all rules together | Process rules in numerical order |

### Key Takeaway

NACLs are useful when we need to quickly block specific IP addresses or IP ranges at the subnet level without changing individual EC2 security groups.

---

## 2. Logging VPC Traffic with VPC Flow Logs

Learned how VPC Flow Logs help monitor network traffic going to and from resources inside a VPC.

### What Are VPC Flow Logs?

VPC Flow Logs capture metadata about network traffic, including:

- Source IP address
- Destination IP address
- Source port
- Destination port
- Protocol
- Traffic action (ACCEPT or REJECT)
- Number of packets and bytes transferred

They help us understand how resources communicate within a VPC and identify connectivity or security issues.

### Types of Traffic Captured

- **ACCEPT:** Records traffic accepted by the relevant network controls.
- **REJECT:** Records traffic rejected by the relevant network controls.
- **ALL:** Records both accepted and rejected traffic.

### Where Can Flow Logs Be Created?

Flow Logs can be configured at different levels:

1. VPC
2. Subnet
3. Network Interface (ENI)

### Flow Log Destinations

Flow Logs can be delivered to:

- Amazon CloudWatch Logs
- Amazon S3
- Amazon Data Firehose

### Example

Suppose an EC2 instance is unable to communicate with another instance.

By checking VPC Flow Logs, we can identify whether the traffic is being accepted or rejected.

If traffic is rejected, we can investigate the security group, NACL, or other network configuration.

### Important Points

- Flow Logs capture network traffic metadata, not actual packet contents.
- They help with troubleshooting and security monitoring.
- They do not directly affect network traffic flow or throughput.
- Not every type of network traffic is captured.

### Key Takeaway

VPC Flow Logs are useful for monitoring network activity, investigating suspicious connections, and troubleshooting connectivity problems.

---

## 3. Setting Up VPC Flow Logs

Learned the process of configuring VPC Flow Logs using the AWS Management Console.

### Steps Covered

1. Open the AWS Management Console.
2. Navigate to the VPC service.
3. Select the VPC that needs monitoring.
4. Choose the option to create a Flow Log.
5. Select the traffic type: ACCEPT, REJECT, or ALL.
6. Choose a destination such as CloudWatch Logs.
7. Configure the required permissions and log settings.
8. Create the Flow Log.
9. Generate network traffic and inspect the log records.

### Example Scenario

An EC2 instance is running a web application.

When HTTP requests are sent to the instance, VPC Flow Logs can capture information about those network connections.

The records can then be viewed in CloudWatch Logs to understand the source, destination, port, and traffic action.

### Key Takeaway

Configuring VPC Flow Logs provides visibility into network connections and helps identify whether traffic is being accepted or rejected.

---

## 4. Capturing Traffic with VPC Traffic Mirroring

Learned how VPC Traffic Mirroring allows us to copy network traffic from supported EC2 network interfaces and send it to monitoring or security appliances.

### What Is Traffic Mirroring?

Traffic Mirroring copies network packets from an ENI and forwards them to a monitoring destination for analysis.

Unlike VPC Flow Logs, which capture metadata, Traffic Mirroring can capture actual packet contents.

### Main Components

#### Traffic Mirror Source

The network interface whose traffic needs to be monitored.

Example: An EC2 instance's ENI.

#### Traffic Mirror Target

The destination where copied traffic is sent.

Supported targets include:
- Network Interfaces
- Network Load Balancers
- Gateway Load Balancer Endpoints

#### Traffic Mirror Filter

Determines which network packets should be captured.

Filters can be configured based on traffic characteristics such as IP addresses and protocols.

#### Traffic Mirror Session

Connects the source, filter, and target to define the traffic mirroring configuration.

### Example

Suppose a company suspects suspicious network activity on an EC2 instance.

Traffic Mirroring can copy selected packets from the instance's ENI and send them to a security monitoring appliance.

The appliance can inspect the packets to identify unusual activity or potential threats.

### Use Cases

- Deep Packet Inspection
- Intrusion Detection
- Security Monitoring
- Network Troubleshooting
- Traffic Analysis

### VPC Flow Logs vs Traffic Mirroring

| VPC Flow Logs | Traffic Mirroring |
|---|---|
| Captures traffic metadata | Copies network packets |
| Records IP addresses, ports, and actions | Supports packet-level inspection |
| Useful for connectivity troubleshooting | Useful for detailed security analysis |
| Does not capture packet contents | Can capture packet contents |

### Key Takeaway

VPC Traffic Mirroring is useful when detailed packet inspection is required, while VPC Flow Logs are better suited for monitoring network connection information.

---

## 5. IPv6 Egress-Only Internet Gateways

Learned how Egress-Only Internet Gateways provide outbound-only internet connectivity for IPv6 resources inside a VPC.

### What Is an Egress-Only Internet Gateway?

An Egress-Only Internet Gateway allows resources using IPv6 to initiate connections to the internet while preventing unsolicited inbound connections.

### Why Is It Needed?

With IPv4, private subnet resources commonly use a NAT Gateway for outbound internet access.

However, IPv6 addresses can be globally routable, so traditional IPv4-style NAT is generally not required.

An Egress-Only Internet Gateway provides outbound-only connectivity for IPv6 traffic.

### Example

Suppose an EC2 instance inside a private subnet uses IPv6.

The instance needs to:
- Download software updates.
- Access external APIs.
- Connect to internet services.

However, external users should not be able to initiate connections to the instance.

An Egress-Only Internet Gateway allows the instance to initiate outbound connections while blocking unsolicited inbound connections.

### How It Works

1. The EC2 instance initiates an IPv6 connection.
2. The route table directs internet-bound IPv6 traffic to the Egress-Only Internet Gateway.
3. The gateway allows the outbound connection.
4. Response traffic for the established connection can return.
5. Unsolicited inbound connections are blocked.

### Route Table Configuration

Example:

- Destination: `::/0`
- Target: Egress-Only Internet Gateway

`::/0` represents all IPv6 addresses.

### Internet Gateway vs NAT Gateway vs Egress-Only Internet Gateway

| Gateway | Purpose |
|---|---|
| Internet Gateway | Provides internet connectivity for IPv4 and IPv6 |
| NAT Gateway | Commonly provides outbound IPv4 connectivity for private subnets |
| Egress-Only Internet Gateway | Provides outbound-only IPv6 connectivity |

### Important Points

- Works with IPv6 traffic.
- Allows outbound connections.
- Blocks unsolicited inbound connections.
- Does not perform NAT.
- Requires appropriate route table configuration.
- Security groups and NACLs still control network traffic.

### Key Takeaway

An Egress-Only Internet Gateway allows IPv6-enabled resources to access the internet without accepting unsolicited inbound connections.

---

## Overall Key Takeaways

- **NACLs:** Help block malicious IP addresses at the subnet level using Deny rules.
- **VPC Flow Logs:** Record network traffic metadata for monitoring and troubleshooting.
- **CloudWatch Logs:** Can store VPC Flow Logs for analysis.
- **VPC Traffic Mirroring:** Copies network packets for detailed security inspection.
- **Flow Logs vs Traffic Mirroring:** Flow Logs capture metadata, while Traffic Mirroring captures packets.
- **Egress-Only Internet Gateway:** Provides outbound-only IPv6 internet connectivity.
- **NAT Gateway vs Egress-Only Internet Gateway:** NAT Gateway is commonly used for private IPv4 outbound connectivity, while Egress-Only Internet Gateway is designed for IPv6.

## Conclusion

Today, I gained a better understanding of advanced VPC networking features and how they are used in real-world AWS environments.

I learned how to block unwanted network traffic using NACLs, monitor connections using VPC Flow Logs, inspect packets using Traffic Mirroring, and provide secure outbound IPv6 connectivity using Egress-Only Internet Gateways.

These concepts are useful for improving network security, troubleshooting connectivity issues, and designing secure AWS network architectures.
