# ShopSmart | Azure Secure Storage & Observability

An independent Azure capstone built in **UK South** for a simulated retailer. The scenario: Finance needs controlled access to invoice files, a vendor occasionally needs temporary read-only access, and operations needs a way to see failed storage requests.

[Full case study (PDF)](ShopSmart-Capstone.pdf) · [Deployment walkthrough and screenshots](#deployment-evidence) · [Example KQL alert query](storage-403-alert.kql)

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

See the [diagnostics screenshots](#diagnostics-and-the-observed-403) for the captured failure.

## Deployment evidence

All 19 screenshots are included below in build order. Open a stage to see its supporting screenshots.

### Resource inventory

![Azure resource inventory](screenshots/01-resource-inventory.png)

*Figure 01. Azure resource inventory.*

### Identity and Finance access

<details>
<summary>View 3 screenshots</summary>

![Finance security group creation](screenshots/02-entra-group-creation.png)

*Figure 02. Finance security group creation.*

![Finance security group in Entra ID](screenshots/03-entra-group-overview.png)

*Figure 03. Finance security group in Entra ID.*

![Finance group assigned Storage Blob Data Contributor](screenshots/04-finance-storage-rbac.png)

*Figure 04. Finance group assigned Storage Blob Data Contributor.*

</details>

### Vendor sharing and SAS validation

<details>
<summary>View 2 screenshots</summary>

![Read-only vendor stored access policy](screenshots/05-vendor-read-policy.png)

*Figure 05. Read-only vendor stored access policy.*

![Demo invoice opened with SAS, with the URL removed](screenshots/06-sas-invoice-validation.png)

*Figure 06. Demo invoice opened with SAS, with the URL removed.*

</details>

### Lifecycle management

![Blob lifecycle tiering and deletion rules](screenshots/07-lifecycle-rules.png)

*Figure 07. Blob lifecycle tiering and deletion rules.*

### Virtual networking and private access

<details>
<summary>View 5 screenshots</summary>

![UK South virtual network and application subnet](screenshots/08-vnet-and-subnet.png)

*Figure 08. UK South virtual network and application subnet.*

![Storage service endpoint and selected-network access](screenshots/09-service-endpoint.png)

*Figure 09. Storage service endpoint and selected-network access.*

![Approved blob private endpoint](screenshots/10-blob-private-endpoint.png)

*Figure 10. Approved blob private endpoint.*

![Private DNS A record](screenshots/11-private-dns-record.png)

*Figure 11. Private DNS A record.*

![Private endpoint DNS configuration](screenshots/12-private-endpoint-dns.png)

*Figure 12. Private endpoint DNS configuration.*

</details>

### Diagnostics and the observed 403

<details>
<summary>View 3 screenshots</summary>

![Log Analytics workspace overview](screenshots/13-log-analytics-workspace.png)

*Figure 13. Log Analytics workspace overview.*

![Blob diagnostic routing to Log Analytics](screenshots/14-blob-diagnostics.png)

*Figure 14. Blob diagnostic routing to Log Analytics.*

![Observed ListBlobs 403 AuthorizationFailure](screenshots/15-observed-storage-403.png)

*Figure 15. Observed ListBlobs 403 AuthorizationFailure.*

</details>

### Alert and email action group

<details>
<summary>View 4 screenshots</summary>

![Original 403 alert query setup](screenshots/16-alert-query.png)

*Figure 16. Original 403 alert query setup.*

![Enabled 403 log-search rule](screenshots/17-alert-enabled.png)

*Figure 17. Enabled 403 log-search rule.*

![Alert condition and query overview](screenshots/18-alert-configuration.png)

*Figure 18. Alert condition and query overview.*

![Warning alert and email action group](screenshots/19-alert-action-group.png)

*Figure 19. Warning alert and email action group.*

</details>

## What I would validate next

- Test DNS resolution and successful blob access from an allowed client, then verify denial from an unapproved network.
- Test the alert with both zero and non-zero failures and confirm email receipt.
- Confirm retention and backup/restore requirements with stakeholders before applying a deletion policy in production.
- Recreate the configuration with repeatable infrastructure as code and define a teardown plan.

This is a documentation and evidence repository, not a deployable application or infrastructure template. No source code or deployment template was supplied.

Reference: [Microsoft Learn: Azure Storage network security](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq)
