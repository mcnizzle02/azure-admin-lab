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

| Alert Settings |
| --- | --- |
| Setting | Proposed value |
| Signal | Availability |
| Threshold type | Static |
| Operator | Less than |
| Threshold | 99% |
| Aggregation | Average |
| Evaluation frequency | 5 minutes |
| Lookback period | 15 minutes |

