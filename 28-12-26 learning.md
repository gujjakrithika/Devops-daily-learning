Today's Learning:

# AWS Learning Log - Dec 28, 2026

## 1. S3 Transfer Acceleration

- Learned how S3 Transfer Acceleration improves file transfer speeds, especially over long distances.
- Uses AWS edge locations to transfer data through the AWS network.
- Useful for applications where users upload large files from different geographic locations.

## 2. S3 Presigned URLs

- Understood how presigned URLs provide temporary access to private S3 objects.
- Can be used for uploading or downloading objects without making the bucket public.
- Access is limited by the URL's expiration time and the permissions of the identity that generated it.

## 3. S3 Access Points

- Learned how S3 Access Points simplify access management for shared buckets.
- Each access point can have its own access policy.
- Useful when different applications or teams require different permissions to the same bucket.

## 4. Optimizing S3 Performance

- Learned how object key prefixes help distribute requests and improve scalability.
- Understood how multipart uploads improve large-file transfers by uploading parts independently.
- **Byte-Range Fetches:** Retrieve specific portions of large objects instead of downloading the entire file.
- **CloudFront Caching:** Improves content delivery by caching frequently accessed objects closer to users.

## 5. S3 Security and Access Control

- Learned how S3 protects stored data using access policies, encryption, and public access restrictions.
- **IAM Policies:** Control what actions IAM users and roles can perform.
- **Bucket Policies:** Resource-based policies that control access to S3 buckets and objects.
- **Access Control Lists (ACLs):** An older method of managing S3 permissions.
- **Block Public Access:** Helps prevent accidental public exposure of S3 data.

## 6. S3 Encryption

Learned about encryption at rest and encryption in transit.

### Encryption at Rest

- **SSE-S3:** Server-side encryption using keys managed by Amazon S3.
- **SSE-KMS:** Uses AWS KMS keys and provides additional control over encryption permissions.
- **SSE-C:** Uses customer-provided encryption keys.

### Encryption in Transit

- Uses HTTPS/TLS to protect data while transferring between applications and S3.
- Helps prevent unauthorized interception of data during transmission.

## 7. S3 Object Lock

- Learned how S3 Object Lock protects object versions from accidental or unauthorized deletion.
- Uses the Write Once, Read Many (WORM) model.
- Useful for protecting important records and meeting data retention requirements.

### Object Lock Retention Modes

- **Governance Mode:** Protects objects but allows authorized users to bypass retention.
- **Compliance Mode:** Provides strict protection where object versions cannot be deleted before the retention period expires.

## 8. S3 Legal Holds

- Learned how legal holds protect object versions from deletion without specifying an expiration date.
- Protection remains active until an authorized user removes the legal hold.
- Useful for preserving records during legal investigations or audits.

## 9. Using S3 Object Lock for Compliance

- Understood how organizations use S3 Object Lock to meet data retention requirements.
- Compliance Mode helps prevent modification or deletion of protected object versions during the retention period.
- Useful for financial records, audit logs, and other important documents.
- Learned that Object Lock supports compliance requirements but does not automatically guarantee regulatory compliance.

## Key Takeaways

- S3 Transfer Acceleration helps improve long-distance file transfers.
- Presigned URLs provide temporary access to private S3 objects.
- S3 Access Points simplify permission management.
- S3 performance can be improved using prefixes, multipart uploads, byte-range requests, and caching.
- IAM policies, bucket policies, and Block Public Access help secure S3 resources.
- S3 encryption protects data both at rest and in transit.
- S3 Object Lock prevents protected object versions from being deleted or overwritten.
- Governance Mode allows authorized bypass, while Compliance Mode enforces strict retention.
- Legal Holds and Object Lock help organizations protect important records.
