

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
|**compression** | **String** | Compression format of the Google Cloud Storage objects. |  |
|**container** | **String** | A container organizes a set of blobs, similar to a directory in a file system. |  [optional] |
|**format** | **String** | The format of the files in the bucket, e.g., \&quot;json\&quot;, \&quot;csv\&quot;, etc. |  |
|**partitionFormat** | **String** | Partition format of your bucket. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), or simple date (&#39;2024/01/01&#39;). |  |
|**partitionFormatTemplate** | **String** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. |  [optional] |
|**prefix** | **String** | The prefix to use when reading from the bucket. This is used to filter objects in the bucket. |  [optional] |
|**recordLocation** | **String** | JSONPath location of the records array in the GraphQL response |  [optional] |
|**region** | **String** | The Azure region where the virtual network is located |  [optional] |
|**storageAccountUrl** | **String** | The Azure storage account URL where flow logs are stored |  [optional] |
|**virtualNetworkName** | **String** | The name of the virtual network for which flow logs are being collected |  [optional] |
|**hostname** | **String** | The Brinqa environment hostname (e.g., \&quot;ssb.brinqa.net\&quot;) |  [optional] |
|**enablePagination** | **Boolean** | Enable pagination support |  [optional] |
|**graphqlQuery** | **String** | The GraphQL query to execute against the endpoint to fetch data |  [optional] |
|**hasNextPagePath** | **String** | JSONPath location to check if there are more pages |  [optional] |
|**intervalSeconds** | **Integer** | Time interval in seconds between consecutive GraphQL API calls |  [optional] |
|**paginationCursorPath** | **String** | JSONPath location for pagination cursor/token |  [optional] |
|**variables** | [**List&lt;MonadGraphqlInputVariable&gt;**](MonadGraphqlInputVariable.md) | GraphQL query variables to pass with each request |  [optional] |
|**accountId** | **String** | ID of account for which the events need to be fetched |  [optional] |
|**endpointUrl** | **String** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. |  |
|**result** | **List&lt;WizResult&gt;** | Result types for Wiz. Ex: &#39;PASSED&#39;, &#39;FAILED&#39;, &#39;ERROR&#39;, &#39;NOT ASSESSED&#39;. |  [optional] |
|**severity** | **List&lt;WizVendorSeverity&gt;** | Severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39;, &#39;NONE&#39;. |  [optional] |
|**status** | **List&lt;WizStatus&gt;** | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. |  [optional] |
|**cloudPlatform** | **List&lt;WizCloudPlatform&gt;** | Cloud Platform types for Wiz. Ex: &#39;AWS&#39;, &#39;AZURE&#39;, &#39;GCP&#39;. |  [optional] |
|**entityType** | **List&lt;WizEntityType&gt;** | Entity types for Wiz. |  |
|**fullSnapshot** | **Boolean** | Re-fetch every resource of the selected entity types on each sync instead of only resources updated since the last sync. |  [optional] |
|**interval** | **Integer** | Minimum number of hours between syncs, in both incremental and full snapshot modes. Values below 24 are raised to 24. The interval timer begins after each sync operation completes. |  [optional] |
|**apiKeyId** | **String** | API Key ID for authentication |  |
|**domainName** | **String** | Domain name of the Cortex XSOAR instance |  |
|**orgSlug** | **String** | Cron expression for scheduling the input |  |
|**repo** | **String** | A repository slug to filter full-scans by. |  [optional] |
|**authConfig** | [**GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig**](GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.md) |  |  [optional] |
|**scope** | [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  |  [optional] |
|**webhookSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**bucketName** | **String** | The name of the Google Cloud Storage bucket to use |  |
|**cron** | **String** | Optional cron schedule to control polling cadence. Blank keeps the default continuous polling. |  [optional] |
|**projectId** | **String** | The Google Cloud project ID to use |  |
|**authType** | **String** | Authentication type (service_account or oauth) |  [optional] |
|**email** | **String** | Email address to use for authenticating with Google Cloud (required for service_account auth). |  [optional] |
|**ingestionDelay** | **Integer** | The ingestion delay in seconds for the data source |  [optional] |
|**query** | **String** | The query to run against the Log Analytics workspace |  |
|**workspaceId** | **String** | The workspace ID of the Log Analytics workspace |  |
|**logType** | **String** |  |  [optional] |
|**baseUrl** | **String** | The base URL of your GraphQL endpoint including the path |  |
|**rate** | **Integer** | The rate at which to generate records (between 1 and 1000) per second |  [optional] |
|**recordType** | **String** | The type of record to generate |  [optional] |
|**customTemplate** | **String** | A custom template using the functions we provide to generate demo data |  [optional] |
|**storyId** | **String** | Filter by the given story. |  [optional] |
|**teamId** | **String** | Filter by the given team. |  [optional] |
|**tenantUrl** | **String** | Unique URL for your Tines instance |  |
|**assetStatus** | **List&lt;WizAssetStatus&gt;** | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. |  [optional] |
|**assetTypes** | **List&lt;WizAssetType&gt;** | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. |  |
|**detectionMethod** | **List&lt;WizDetectionMethod&gt;** | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. |  [optional] |
|**vendorSeverity** | **List&lt;WizVendorSeverity&gt;** | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; |  [optional] |



## Enum: LogCategoryEnum

| Name | Value |
|---- | -----|
| KUBE_AUDIT_ADMIN | &quot;kube-audit-admin&quot; |
| KUBE_AUDIT | &quot;kube-audit&quot; |



