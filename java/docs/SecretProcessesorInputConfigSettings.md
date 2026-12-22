

# SecretProcessesorInputConfigSettings


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, Data is fetched since one year ago. All syncs thereafter will be of incremental data. |  [optional] |
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clusterResourceId** | **String** |  |  [optional] |
|**logCategory** | [**LogCategoryEnum**](#LogCategoryEnum) |  |  |
|**source** | [**AksAuditLogsSourceConfig**](AksAuditLogsSourceConfig.md) |  |  [optional] |
|**tenantId** | **String** | The tenant ID of the Azure AD application |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**correlationId** | **String** | The correlation ID of the log |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**resourceGroupName** | **String** | The name of the resource group containing the virtual network |  [optional] |
|**resourceProvider** | **String** | The provider of the resource |  [optional] |
|**resourceUri** | **String** | The URI of the resource |  [optional] |
|**subscriptionId** | **String** | The Azure subscription ID where the virtual network and storage account are located |  [optional] |
|**accountUrl** | **String** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. |  [optional] |
|**compression** | **String** | The compression format of objects in the Azure container |  [optional] |
|**container** | **String** | A container organizes a set of blobs, similar to a directory in a file system. |  [optional] |
|**format** | **String** | File format of the Blob storage objects in Azure. |  [optional] |
|**partitionFormat** | **String** | Partition format of your Azure container. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), simple date (&#39;2024/01/01&#39;), or custom (specify your own template in PartitionFormatTemplate). |  [optional] |
|**partitionFormatTemplate** | **String** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. |  [optional] |
|**prefix** | **String** | An optional prefix for Azure object keys to organize data within the container |  [optional] |
|**recordLocation** | **String** | Location of the record in the object. Applies only for JSON objects. Leave empty for the entire record. |  [optional] |
|**region** | **String** | The Azure region where the virtual network is located |  [optional] |
|**storageAccountUrl** | **String** | The Azure storage account URL where flow logs are stored |  [optional] |
|**virtualNetworkName** | **String** | The name of the virtual network for which flow logs are being collected |  [optional] |
|**authConfig** | [**GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig**](GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.md) |  |  [optional] |
|**scope** | [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  |  [optional] |
|**webhookSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**authType** | **String** | Authentication type (service_account or oauth) |  [optional] |
|**email** | **String** | Email address to use for authenticating with Google Cloud (required for service_account auth). |  [optional] |
|**ingestionDelay** | **Integer** | The ingestion delay in seconds for the data source |  [optional] |
|**query** | **String** | The query to run against the Log Analytics workspace |  |
|**workspaceId** | **String** | The workspace ID of the Log Analytics workspace |  |
|**logType** | **String** |  |  [optional] |
|**rate** | **Integer** | The rate at which to generate records (between 1 and 1000) per second |  [optional] |
|**recordType** | **String** | The type of record to generate |  [optional] |
|**customTemplate** | **String** | A custom template using the functions we provide to generate demo data |  [optional] |
|**storyId** | **String** | Filter by the given story. |  [optional] |
|**teamId** | **String** | Filter by the given team. |  [optional] |
|**tenantUrl** | **String** | Unique URL for your Tines instance |  |
|**assetStatus** | **List&lt;WizAssetStatus&gt;** | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. |  [optional] |
|**assetTypes** | **List&lt;WizAssetType&gt;** | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. |  |
|**detectionMethod** | **List&lt;WizDetectionMethod&gt;** | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. |  [optional] |
|**endpointUrl** | **String** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. |  |
|**status** | **List&lt;WizStatus&gt;** | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. |  [optional] |
|**vendorSeverity** | **List&lt;WizVendorSeverity&gt;** | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; |  [optional] |



## Enum: LogCategoryEnum

| Name | Value |
|---- | -----|
| KUBE_AUDIT_ADMIN | &quot;kube-audit-admin&quot; |
| KUBE_AUDIT | &quot;kube-audit&quot; |



