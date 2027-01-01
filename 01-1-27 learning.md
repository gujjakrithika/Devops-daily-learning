# AWS Learning Log - Jan 1, 2027

## 1. AWS Directory Services

Learned how AWS Directory Services help organizations manage user authentication and directory services in AWS.

- **AWS Managed Microsoft AD:** Provides managed Microsoft Active Directory in AWS, supporting user management, Group Policies, and AD trust relationships.
- **AD Connector:** Acts as a gateway between AWS applications and existing on-premises Active Directory without storing directory data in AWS.
- **Simple AD:** Provides basic Active Directory-compatible functionality for smaller workloads.

### Active Directory Trusts
- **One-Way Trust:** Allows authentication across domains in one direction.
- **Two-Way Trust:** Allows authentication in both directions, subject to resource permissions.

## 2. AWS IAM Identity Center

- Learned how IAM Identity Center provides centralized Single Sign-On (SSO) for accessing multiple AWS accounts and supported applications.
- **AWS Organizations:** Helps centrally manage multiple AWS accounts.
- **Permission Sets:** Define the permissions users or groups receive when accessing an AWS account.
- **Application Assignments:** Control access to integrated applications such as Salesforce and Jira.
- **Attribute-Based Access Control (ABAC):** Uses attributes such as department or job role to manage permissions.
- **Identity Providers:** IAM Identity Center can integrate with existing identity providers such as Microsoft Entra ID and Okta.

## 3. Troubleshooting Overlapping IAM Policies

Learned how AWS evaluates permissions when multiple IAM policies apply to the same request.

- **Explicit Deny:** Always overrides an Allow.
- **Implicit Deny:** Access is denied when no applicable policy allows the action.
- Permissions can be affected by identity-based policies, resource-based policies, Service Control Policies (SCPs), and permissions boundaries.
- Understood the importance of checking all applicable policies when troubleshooting access issues.

## 4. Custom Conditions in IAM Policies

- Learned how IAM conditions provide additional control over when permissions are applied.
- **Condition Keys:** Define which request attributes AWS evaluates.
- **Condition Operators:** Compare values using operators such as `StringEquals`, `IpAddress`, and `Bool`.

### Important Condition Keys
- `aws:SourceIp` - Checks the source IP address of a request.
- `aws:PrincipalOrgID` - Checks whether a principal belongs to a specific AWS Organization.
- `aws:MultiFactorAuthPresent` - Checks MFA authentication context.
- `aws:CurrentTime` - Applies conditions based on request time.

## 5. Using SourceIP in IAM Policies

- Learned how `aws:SourceIp` can restrict AWS access based on the request's source IP address.
- Useful for allowing access from approved office networks.
- Understood how IP-based conditions can improve access security.
- Learned that other applicable policies must also be considered when enforcing restrictions.

## 6. Using External IDs for Assuming IAM Roles

- Learned how IAM roles provide temporary permissions through AWS Security Token Service (STS).
- **AssumeRole:** Allows authorized identities to temporarily use an IAM role's permissions.
- **External ID:** Adds an extra condition when third-party services assume IAM roles.
- Helps prevent the **confused deputy problem** during cross-account access.
- Useful when granting controlled access to external service providers.

## Key Takeaways

- AWS Directory Services provide different options for managing Active Directory requirements.
- IAM Identity Center simplifies centralized access to multiple AWS accounts.
- Permission Sets define access levels, while ABAC provides attribute-based permissions.
- Explicit Deny always takes priority over Allow in IAM policy evaluation.
- IAM conditions help enforce more specific access requirements.
- SourceIP conditions can restrict access based on network location.
- External IDs help secure third-party cross-account role access.
