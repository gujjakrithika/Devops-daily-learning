Today's Learning:
---

## Topics Covered

### AWS Global Infrastructure
Learned how AWS organizes its cloud infrastructure using Regions, Availability Zones (AZs), and Edge Locations. Understood how multiple AZs within a Region improve application availability and fault tolerance.

### AWS Shared Responsibility Model
Learned that AWS is responsible for security **of the cloud** (hardware, networking, data centers), while customers are responsible for security **in the cloud** (users, permissions, applications, and data).

### AWS Well-Architected Framework
Studied the six pillars:
- Operational Excellence
- Security
- Reliability
- Performance Efficiency
- Cost Optimization
- Sustainability

Understood how these pillars help design secure, reliable, and cost-effective cloud solutions.

### High Availability, Fault Tolerance, RTO & RPO
Learned the differences between:
- High Availability (minimizing downtime)
- Fault Tolerance (continuous operation during failures)
- RTO (Recovery Time Objective)
- RPO (Recovery Point Objective)

### AWS CLI Basics
Learned how AWS CLI is configured and used to interact with AWS services through command-line commands.

#### Sample Commands
```bash
aws configure
aws s3 ls
```

---

## Container Security Lab

### Creating Secure Container Images
Learned how to:
- Scan container images using Trivy
- Identify and remediate vulnerabilities
- Update vulnerable base images
- Reduce attack surface using multi-stage builds
- Run containers as non-root users

#### Sample Commands
```bash
docker build -t my-secure-app .
trivy image my-secure-app
```

### Running Containers Securely
Learned security best practices such as:
- Dropping unnecessary Linux capabilities
- Avoiding privileged containers
- Using read-only filesystems
- Setting CPU and memory limits
- Running containers as non-root users

#### Sample Commands
```bash
docker run --read-only busybox
docker run --cpus="0.5" busybox
docker run --user 1001:1001 busybox
```

### Managing Sensitive Data
Learned different approaches for handling secrets:
- Hardcoded secrets (not recommended)
- Environment variables
- HashiCorp Vault for centralized secret management

#### Sample Commands
```bash
vault kv put secret/database
vault token create
```

### Monitoring Suspicious Activity
Learned how runtime security monitoring works using:
- Falco for container activity monitoring
- Wazuh for security event analysis and alerting

Understood how suspicious actions such as opening shells in containers or modifying sensitive files can be detected and investigated.

---

## Key Takeaways

- Keep container base images updated and scan them regularly for vulnerabilities.
- Use multi-stage builds to create smaller and more secure images.
- Follow the principle of least privilege when running containers.
- Avoid hardcoding secrets and use tools like Vault for secure secret management.
- Continuous monitoring with tools such as Falco and Wazuh helps detect suspicious activity early.
- AWS infrastructure is built around Regions, AZs, and Edge Locations to provide scalability and high availability.
- Understanding the Shared Responsibility Model is essential for securing cloud workloads.
