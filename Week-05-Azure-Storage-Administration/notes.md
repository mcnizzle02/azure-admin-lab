## Storage Data Protection

Storage Account: stcontosodevlab01

- Blob soft delete: Enabled (7 days)
- Container soft delete: Enabled (7 days)
- Blob versioning: Disabled
- Point-in-time restore: Disabled
- Change feed: Disabled

Purpose:
Protect lab files against accidental deletion
while minimizing additional storage costs.

## Storage Encryption

Storage Account: stcontosodevlab01

- Encryption: Microsoft-managed keys
- Infrastructure encryption: Disabled
- Secure transfer required: Enabled

Purpose:
Protect stored data and secure connections
without additional key management complexity.

## Exercise 3: Private Blob Container

Storage Account: stcontosodevlab01
Container: project-documents

Configuration:
- Anonymous access: Disabled
- Storage account key access: Disabled
- Microsoft Entra authorization: Enabled

Purpose:
Store Contoso project documents securely
using identity-based access controls.

## Exercise 3E: Blob Upload

Storage Account: stcontosodevlab01
Container: project-documents
Blob: contoso-storage-test.txt

Actions:
- Created a sample text document
- Uploaded it as a block blob
- Verified the blob appeared in the container
- Reviewed blob properties

Security:
- Private container
- Microsoft Entra authorization
- Storage Blob Data Contributor
- Selected-network firewall

## Exercise 3F: Blob Soft Delete and Recovery

Storage Account: stcontosodevlab01
Container: project-documents
Blob: contoso-storage-test.txt

Protection:
- Blob soft delete enabled
- Retention period: 7 days

Actions:
- Deleted a test blob
- Located the soft-deleted blob
- Restored it using Undelete
- Verified the file was accessible again

Lesson:
Soft delete provides a recovery window for
accidentally deleted blob data.

## Role Assignments

Role given was Storage Blob Data Contributor. This was done for least privilege and that matters because when deciding which access someone should have you have to determine what job needs to be done first
Then provide that person with just the amount of permissions needed to complete their job. 

## Exercise 4B: Container-Level RBAC

Storage Account: stcontosodevlab01
Container: project-documents
Test Identity: LAB-hruser01

Role: Storage Blob Data Reader
Scope: project-documents container

Purpose:
Allow the project reviewer to read and
download blobs without modification rights.

## Exercise 5: Storage Lifecycle Management

Storage Account: stcontosodevlab01
Rule: move-project-documents-to-cool

Configuration:
- Scope: project-documents container
- Blob type: Block blobs
- Condition: Last modified > 30 days
- Action: Move to Cool storage
- Automatic deletion: Disabled

Purpose:
Automatically transition older project documents
to a lower-cost storage tier.

## Exercise 6: Storage Cost Monitoring

Storage Account: stcontosodevlab01

Cost Review:
- Total subscription cost: [actual value]
- Storage cost: [actual value]
- Budget threshold: $40/month

Metrics Reviewed:
- Used capacity
- Transactions
- Availability

Objective:
Monitor storage consumption and identify
potential opportunities to optimize costs.

## Week 5 Cost Review

Period: December 2026
Storage-filtered actual cost: $0.24
Monthly budget: $40.00
Unfiltered subscription cost: Pending verification

Note:
Storage costs were reviewed separately from
the total subscription cost.

## Final Week 5 Cost Review

Period: December 2026
Subscription: contoso-design-group

Actual total cost: $0.34
Storage: $0.24
Virtual Machines: $0.10
Bandwidth: Less than $0.01

Monthly budget alert: $40.00

Conclusion:
Azure lab spending remains well below
the preferred $40 total project budget.
