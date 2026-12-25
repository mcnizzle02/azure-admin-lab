## Exercise: Azure Activity Logs

Resource: VM-DEV-LINUX01

Objective:
Investigate management operations performed
on an Azure virtual machine.

Operations Reviewed:
- VM start
- VM restart
- VM deallocation

Observations:
[Record actual events and timestamps]

Key Learning:
Activity Logs provide an audit trail of
Azure resource management operations.

## Exercise: Log Analytics Workspace

Workspace: law-contoso-dev-01
Resource Group: RG-Contoso-Development
Region: East US

Purpose:
Centralize Azure diagnostic logs for
monitoring and troubleshooting.

Cost Control:
Review data ingestion and retention
before enabling diagnostic collection.

## Log Analytics Cost Configuration

Workspace: law-contoso-dev-01

Pricing tier: [observed value]
Data retention: [observed days]
Daily cap: [observed setting]
Data ingestion: [observed amount]

Objective:
Understand Log Analytics retention and
ingestion controls before collecting logs.

## Storage Diagnostic Settings

Created a diagnostic setting for the storage account to limit the amount of logs in ingest.
Diagnostic Setting Nam: diag-contoso-blob-01
Storage Read - Enabled
Storage Write - Enabled
Storage Delete - Enabled
Destination - Send to Log Analytics workspace
Workspace - law-contoso-dev-01
Reason: I limited the amount of log ingestions in order to keep the cost of the lab down. 

## Blob Diagnostic Logging

Storage Account: stcontosodevlab01
Diagnostic Setting: diag-contoso-blob-01
Workspace: law-contoso-dev-01

Categories:
- StorageRead
- StorageWrite
- StorageDelete

Destination: Log Analytics
Table mode: Resource specific (if available)

Purpose:
Investigate Blob Storage operations,
including access, uploads, and deletions.

## Blob KQL Query

StorageBlobLogs
| where TimeGenerated > ago(2h)
| where AccountName == "stcontosodevlab01"
| project TimeGenerated, OperationName, Category, StatusCode, AuthenticationType
| order by TimeGenerated desc
| take 20

## Azure Monitor Alerts

Created an alert to notify me if a certain percentage of the storage becomes unavailable. 

| Setting | Proposed value |
|---|---|
| Signal | Availability |
| Threshold type | Static |
| Operator | Less than |
| Threshold | 99% |
| Aggregation | Average |
| Evaluation frequency | 5 minutes |
| Lookback period | 15 minutes |

## Azure Monitor Alert Testing

Alert Rule: alert-contoso-storage-availability
Action Group: ag-contoso-storage-alerts

Condition:
- Availability below 99%
- Average aggregation
- 5-minute evaluation
- 15-minute lookback

Test Results:
- Action group email test: Successful
- Notification received: Yes
- Metric threshold triggering: Not tested
- Final alert state: Disabled

Estimated alert condition cost: $0.10/month

## Week 6 Monitoring Cost Review

Subscription: contoso-design-group

Previous observed cost: $0.34
Current actual cost: $0.50

Log Analytics:
- Workspace: law-contoso-dev-01
- Retention: 30 days
- Daily cap: None
- Data ingestion: 0.00GB

Alert:
- Rule: alert-contoso-storage-availability
- Status: Disabled

Diagnostic logging:
- Setting: diag-contoso-blob-01
- Status: Enabled

## Week 6 Final Cost Review

Actual subscription cost: $0.50
Previous observed cost: $0.34
Increase: $0.16

Log Analytics reported ingestion: 0.00 GB
Workspace: law-contoso-dev-01
Retention: 30 days

Availability alert: Disabled
Action group email test: Successful
Blob diagnostic setting: Deleted

