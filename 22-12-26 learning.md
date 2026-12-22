Today's Learning:

# AWS Learning Log - Dec 22, 2026

## 1. Amazon S3 Storage Classes

Learned about the different S3 storage classes and how they help optimize storage costs based on data access frequency.

- **S3 Standard:** Used for frequently accessed data.
- **S3 Intelligent-Tiering:** Automatically optimizes storage costs based on changing access patterns.
- **S3 Standard-IA:** Used for infrequently accessed data that needs immediate retrieval.
- **S3 One Zone-IA:** Stores infrequently accessed data in a single Availability Zone.
- **S3 Glacier Instant Retrieval:** Archival storage with immediate data access.
- **S3 Glacier Flexible Retrieval:** Used for archived data where retrieval can take minutes to hours.
- **S3 Glacier Deep Archive:** Low-cost storage for long-term archival data.

## 2. Amazon S3 Versioning

- Learned how versioning maintains multiple versions of the same object.
- Helps recover previous versions when objects are accidentally overwritten or deleted.
- Understood the three versioning states: Unversioned, Enabled, and Suspended.
- Learned about delete markers and how they affect object visibility.
- Understood that storing multiple versions can increase storage costs.

## 3. Amazon S3 Lifecycle Policies

- Learned how lifecycle rules automatically manage objects based on configured conditions.
- **Transition Actions:** Move objects between storage classes to optimize costs.
- **Expiration Actions:** Automatically delete objects after a specified period.
- Lifecycle rules can also manage older object versions.
- Useful for managing application logs, backups, and archived files.

## 4. Amazon S3 Replication

Learned how S3 Replication automatically copies objects between buckets.

- **Same-Region Replication (SRR):** Replicates objects between buckets in the same AWS Region.
- **Cross-Region Replication (CRR):** Replicates objects between buckets in different AWS Regions.
- Useful for disaster recovery, compliance, and maintaining additional copies of data.
- Versioning must be enabled on both source and destination buckets.
- Replication is asynchronous, so copies may not appear immediately.

## 5. S3 Batch Operations

- Learned how S3 Batch Operations performs actions on large numbers of objects.
- Supports operations such as copying objects, updating tags, and invoking Lambda functions.
- Uses a manifest to identify the objects that need processing.
- Useful when managing thousands or millions of S3 objects.

## 6. Amazon S3 Select

- Learned how S3 Select retrieves specific data from an object using SQL expressions.
- Helps avoid retrieving an entire file when only selected records are required.
- Supports formats such as CSV, JSON, and Parquet.
- Understood that S3 Select is a legacy feature and is no longer available to new AWS customers.

## 7. S3 Event Notifications

- Learned how S3 can automatically trigger actions when events occur, such as object uploads or deletions.
- **Amazon SNS:** Sends notifications to subscribers.
- **Amazon SQS:** Stores event messages in a queue for processing.
- **AWS Lambda:** Executes code automatically in response to supported S3 events.
- Useful for automating file processing and notification workflows.

## 8. AWS Lambda Functions

- Learned that AWS Lambda is a serverless compute service that runs code without managing servers.
- Lambda functions can be triggered by events from AWS services such as S3.
- Supports programming languages such as Python, Node.js, and Java.
- Automatically scales based on incoming requests, subject to concurrency limits.
- A single Lambda invocation can run for a maximum of 15 minutes.
- Understood how Lambda can process uploaded S3 objects automatically.

### Example: S3 and Lambda Integration

1. A user uploads an image to an S3 bucket.
2. S3 generates an ObjectCreated event.
3. The event triggers a Lambda function.
4. Lambda processes or resizes the uploaded image.
5. The processed image is saved back to S3.

## Key Takeaways

- S3 Storage Classes help optimize costs based on data access requirements.
- Versioning protects against accidental overwrites and helps recover deleted objects.
- Lifecycle Policies automate object transitions and expiration.
- Replication maintains copies of objects across buckets and Regions.
- S3 Batch Operations is useful for processing large numbers of existing objects.
- S3 Select allows querying selected data from objects where the feature is available.
- S3 Event Notifications help automate workflows using SNS, SQS, and Lambda.
- AWS Lambda enables event-driven processing without managing servers.
