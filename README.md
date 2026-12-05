# ShopSmart | Azure Secure Storage & Observability

An independent Azure capstone built in **UK South** for a simulated retailer. The scenario: Finance needs controlled access to invoice files, a vendor occasionally needs temporary read-only access, and operations needs a way to see failed storage requests.

[Full case study (PDF)](ShopSmart-Capstone.pdf) · [19 redacted evidence screenshots (ZIP)](ShopSmart-Evidence.zip) · [Example KQL alert query](storage-403-alert.kql)

## Architecture

```mermaid
flowchart LR
    F["Finance team"] --> E["Microsoft Entra group + Azure RBAC"]
    E --> B["Azure Blob Storage • invoices"]
    V["Vendor on a permitted network"] --> S["Short-lived, read-only SAS"]
    S --> B
    A["Application subnet"] --> P["Blob private endpoint"]
    D["Private DNS zone"] -. resolves storage hostname .-> P
    P --> B
    B --> L["Lifecycle rules"]
    B --> W["StorageBlobLogs • Log Analytics"]
    W --> M["Azure Monitor log-search alert"]
    M --> G["Email action group"]
```

The lab exercised a service endpoint with selected-network access and configured Private Endpoint plus Private DNS. A SAS authorises a request but does not bypass storage network restrictions. Disabling public network access for a private-only design was a recommendation, not a claim about this lab.

## What was built and checked

| Area | Lab evidence |
| --- | --- |
| Identity | Finance Entra security group assigned **Storage Blob Data Contributor** at storage-account scope. |
| Vendor access | A stored access policy with a one-hour read window. The demo invoice opened using a SAS. The credential is not included. |
| Lifecycle | Rules configured to move unchanged blobs to Cool after 30 days, Cold after 90 days, and delete after 365 days. The policies were shown, not observed after each interval. |
| Networking | Storage service endpoint and selected-network configuration; approved blob private endpoint and Private DNS A record documented. |
| Observability | Storage diagnostics routed to Log Analytics. A `ListBlobs` request returned an observed **403 AuthorizationFailure** in `StorageBlobLogs`. |
| Alerting | Azure Monitor log-search alert enabled with an email action group configured. Alert firing and email receipt were not independently verified. |

## Engineering lesson: a count of zero can still return a row

The lab query used `summarize FailedRequests = count()` with a threshold of **table rows > 0**. That aggregation can return one row even with zero matching failures. The [example query](storage-403-alert.kql) filters out the zero-count row so the measurement matches the intent. This is a recommended refinement, not a deployed or tested change.

![Log Analytics query results showing a 403 AuthorizationFailure](Observed-storage-403.png)

More evidence: [Lifecycle rules](Lifecycle-rules.png) · [Private endpoint DNS configuration](Private-Endpoint-DNS.png)

## What I would validate next

- Test DNS resolution and successful blob access from an allowed client, then verify denial from an unapproved network.
- Test the alert with both zero and non-zero failures and confirm email receipt.
- Confirm retention and backup/restore requirements with stakeholders before applying a deletion policy in production.
- Recreate the configuration with repeatable infrastructure as code and define a teardown plan.

This is a documentation and evidence repository, not a deployable application or infrastructure template. No source code or deployment template was supplied.

Reference: [Microsoft Learn: Azure Storage network security](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq)
