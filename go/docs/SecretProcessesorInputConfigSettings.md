# SecretProcessesorInputConfigSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, Data is fetched since one year ago. All syncs thereafter will be of incremental data. | [optional] 
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClusterResourceId** | Pointer to **string** |  | [optional] 
**LogCategory** | **string** |  | 
**Source** | Pointer to [**AksAuditLogsSourceConfig**](AksAuditLogsSourceConfig.md) |  | [optional] 
**TenantId** | **string** | The tenant ID of the Azure AD application | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**CorrelationId** | Pointer to **string** | The correlation ID of the log | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**ResourceGroupName** | Pointer to **string** | The name of the resource group containing the virtual network | [optional] 
**ResourceProvider** | Pointer to **string** | The provider of the resource | [optional] 
**ResourceUri** | Pointer to **string** | The URI of the resource | [optional] 
**SubscriptionId** | Pointer to **string** | The Azure subscription ID where the virtual network and storage account are located | [optional] 
**AccountUrl** | Pointer to **string** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**Compression** | Pointer to **string** | The compression format of objects in the Azure container | [optional] 
**Container** | Pointer to **string** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**Format** | Pointer to **string** | File format of the Blob storage objects in Azure. | [optional] 
**PartitionFormat** | Pointer to **string** | Partition format of your Azure container. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), simple date (&#39;2024/01/01&#39;), or custom (specify your own template in PartitionFormatTemplate). | [optional] 
**PartitionFormatTemplate** | Pointer to **string** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. | [optional] 
**Prefix** | Pointer to **string** | An optional prefix for Azure object keys to organize data within the container | [optional] 
**RecordLocation** | Pointer to **string** | Location of the record in the object. Applies only for JSON objects. Leave empty for the entire record. | [optional] 
**Region** | Pointer to **string** | The Azure region where the virtual network is located | [optional] 
**StorageAccountUrl** | Pointer to **string** | The Azure storage account URL where flow logs are stored | [optional] 
**VirtualNetworkName** | Pointer to **string** | The name of the virtual network for which flow logs are being collected | [optional] 
**AuthConfig** | Pointer to [**GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig**](GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.md) |  | [optional] 
**Scope** | Pointer to [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  | [optional] 
**WebhookSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**AuthType** | Pointer to **string** | Authentication type (service_account or oauth) | [optional] 
**Email** | Pointer to **string** | Email address to use for authenticating with Google Cloud (required for service_account auth). | [optional] 
**IngestionDelay** | Pointer to **int32** | The ingestion delay in seconds for the data source | [optional] 
**Query** | **string** | The query to run against the Log Analytics workspace | 
**WorkspaceId** | **string** | The workspace ID of the Log Analytics workspace | 
**LogType** | Pointer to **string** |  | [optional] 
**Rate** | Pointer to **int32** | The rate at which to generate records (between 1 and 1000) per second | [optional] 
**RecordType** | Pointer to **string** | The type of record to generate | [optional] 
**CustomTemplate** | Pointer to **string** | A custom template using the functions we provide to generate demo data | [optional] 
**StoryId** | Pointer to **string** | Filter by the given story. | [optional] 
**TeamId** | Pointer to **string** | Filter by the given team. | [optional] 
**TenantUrl** | **string** | Unique URL for your Tines instance | 
**AssetStatus** | Pointer to [**[]WizAssetStatus**](WizAssetStatus.md) | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. | [optional] 
**AssetTypes** | [**[]WizAssetType**](WizAssetType.md) | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. | 
**DetectionMethod** | Pointer to [**[]WizDetectionMethod**](WizDetectionMethod.md) | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. | [optional] 
**EndpointUrl** | **string** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. | 
**Status** | Pointer to [**[]WizStatus**](WizStatus.md) | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. | [optional] 
**VendorSeverity** | Pointer to [**[]WizVendorSeverity**](WizVendorSeverity.md) | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; | [optional] 

## Methods

### NewSecretProcessesorInputConfigSettings

`func NewSecretProcessesorInputConfigSettings(clientId ModelsSecret, clientSecret ModelsSecret, logCategory string, tenantId string, webhookSecret ModelsSecret, query string, workspaceId string, tenantUrl string, assetTypes []WizAssetType, endpointUrl string, ) *SecretProcessesorInputConfigSettings`

NewSecretProcessesorInputConfigSettings instantiates a new SecretProcessesorInputConfigSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecretProcessesorInputConfigSettingsWithDefaults

`func NewSecretProcessesorInputConfigSettingsWithDefaults() *SecretProcessesorInputConfigSettings`

NewSecretProcessesorInputConfigSettingsWithDefaults instantiates a new SecretProcessesorInputConfigSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *SecretProcessesorInputConfigSettings) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *SecretProcessesorInputConfigSettings) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *SecretProcessesorInputConfigSettings) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *SecretProcessesorInputConfigSettings) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *SecretProcessesorInputConfigSettings) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *SecretProcessesorInputConfigSettings) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *SecretProcessesorInputConfigSettings) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) GetClusterResourceId() string`

GetClusterResourceId returns the ClusterResourceId field if non-nil, zero value otherwise.

### GetClusterResourceIdOk

`func (o *SecretProcessesorInputConfigSettings) GetClusterResourceIdOk() (*string, bool)`

GetClusterResourceIdOk returns a tuple with the ClusterResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) SetClusterResourceId(v string)`

SetClusterResourceId sets ClusterResourceId field to given value.

### HasClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) HasClusterResourceId() bool`

HasClusterResourceId returns a boolean if a field has been set.

### GetLogCategory

`func (o *SecretProcessesorInputConfigSettings) GetLogCategory() string`

GetLogCategory returns the LogCategory field if non-nil, zero value otherwise.

### GetLogCategoryOk

`func (o *SecretProcessesorInputConfigSettings) GetLogCategoryOk() (*string, bool)`

GetLogCategoryOk returns a tuple with the LogCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogCategory

`func (o *SecretProcessesorInputConfigSettings) SetLogCategory(v string)`

SetLogCategory sets LogCategory field to given value.


### GetSource

`func (o *SecretProcessesorInputConfigSettings) GetSource() AksAuditLogsSourceConfig`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *SecretProcessesorInputConfigSettings) GetSourceOk() (*AksAuditLogsSourceConfig, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *SecretProcessesorInputConfigSettings) SetSource(v AksAuditLogsSourceConfig)`

SetSource sets Source field to given value.

### HasSource

`func (o *SecretProcessesorInputConfigSettings) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetTenantId

`func (o *SecretProcessesorInputConfigSettings) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *SecretProcessesorInputConfigSettings) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.


### GetUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *SecretProcessesorInputConfigSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetCorrelationId

`func (o *SecretProcessesorInputConfigSettings) GetCorrelationId() string`

GetCorrelationId returns the CorrelationId field if non-nil, zero value otherwise.

### GetCorrelationIdOk

`func (o *SecretProcessesorInputConfigSettings) GetCorrelationIdOk() (*string, bool)`

GetCorrelationIdOk returns a tuple with the CorrelationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCorrelationId

`func (o *SecretProcessesorInputConfigSettings) SetCorrelationId(v string)`

SetCorrelationId sets CorrelationId field to given value.

### HasCorrelationId

`func (o *SecretProcessesorInputConfigSettings) HasCorrelationId() bool`

HasCorrelationId returns a boolean if a field has been set.

### GetRateLimit

`func (o *SecretProcessesorInputConfigSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SecretProcessesorInputConfigSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SecretProcessesorInputConfigSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SecretProcessesorInputConfigSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) GetResourceGroupName() string`

GetResourceGroupName returns the ResourceGroupName field if non-nil, zero value otherwise.

### GetResourceGroupNameOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceGroupNameOk() (*string, bool)`

GetResourceGroupNameOk returns a tuple with the ResourceGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) SetResourceGroupName(v string)`

SetResourceGroupName sets ResourceGroupName field to given value.

### HasResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) HasResourceGroupName() bool`

HasResourceGroupName returns a boolean if a field has been set.

### GetResourceProvider

`func (o *SecretProcessesorInputConfigSettings) GetResourceProvider() string`

GetResourceProvider returns the ResourceProvider field if non-nil, zero value otherwise.

### GetResourceProviderOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceProviderOk() (*string, bool)`

GetResourceProviderOk returns a tuple with the ResourceProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceProvider

`func (o *SecretProcessesorInputConfigSettings) SetResourceProvider(v string)`

SetResourceProvider sets ResourceProvider field to given value.

### HasResourceProvider

`func (o *SecretProcessesorInputConfigSettings) HasResourceProvider() bool`

HasResourceProvider returns a boolean if a field has been set.

### GetResourceUri

`func (o *SecretProcessesorInputConfigSettings) GetResourceUri() string`

GetResourceUri returns the ResourceUri field if non-nil, zero value otherwise.

### GetResourceUriOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceUriOk() (*string, bool)`

GetResourceUriOk returns a tuple with the ResourceUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceUri

`func (o *SecretProcessesorInputConfigSettings) SetResourceUri(v string)`

SetResourceUri sets ResourceUri field to given value.

### HasResourceUri

`func (o *SecretProcessesorInputConfigSettings) HasResourceUri() bool`

HasResourceUri returns a boolean if a field has been set.

### GetSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) GetSubscriptionId() string`

GetSubscriptionId returns the SubscriptionId field if non-nil, zero value otherwise.

### GetSubscriptionIdOk

`func (o *SecretProcessesorInputConfigSettings) GetSubscriptionIdOk() (*string, bool)`

GetSubscriptionIdOk returns a tuple with the SubscriptionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) SetSubscriptionId(v string)`

SetSubscriptionId sets SubscriptionId field to given value.

### HasSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) HasSubscriptionId() bool`

HasSubscriptionId returns a boolean if a field has been set.

### GetAccountUrl

`func (o *SecretProcessesorInputConfigSettings) GetAccountUrl() string`

GetAccountUrl returns the AccountUrl field if non-nil, zero value otherwise.

### GetAccountUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountUrlOk() (*string, bool)`

GetAccountUrlOk returns a tuple with the AccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountUrl

`func (o *SecretProcessesorInputConfigSettings) SetAccountUrl(v string)`

SetAccountUrl sets AccountUrl field to given value.

### HasAccountUrl

`func (o *SecretProcessesorInputConfigSettings) HasAccountUrl() bool`

HasAccountUrl returns a boolean if a field has been set.

### GetCompression

`func (o *SecretProcessesorInputConfigSettings) GetCompression() string`

GetCompression returns the Compression field if non-nil, zero value otherwise.

### GetCompressionOk

`func (o *SecretProcessesorInputConfigSettings) GetCompressionOk() (*string, bool)`

GetCompressionOk returns a tuple with the Compression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompression

`func (o *SecretProcessesorInputConfigSettings) SetCompression(v string)`

SetCompression sets Compression field to given value.

### HasCompression

`func (o *SecretProcessesorInputConfigSettings) HasCompression() bool`

HasCompression returns a boolean if a field has been set.

### GetContainer

`func (o *SecretProcessesorInputConfigSettings) GetContainer() string`

GetContainer returns the Container field if non-nil, zero value otherwise.

### GetContainerOk

`func (o *SecretProcessesorInputConfigSettings) GetContainerOk() (*string, bool)`

GetContainerOk returns a tuple with the Container field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainer

`func (o *SecretProcessesorInputConfigSettings) SetContainer(v string)`

SetContainer sets Container field to given value.

### HasContainer

`func (o *SecretProcessesorInputConfigSettings) HasContainer() bool`

HasContainer returns a boolean if a field has been set.

### GetFormat

`func (o *SecretProcessesorInputConfigSettings) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *SecretProcessesorInputConfigSettings) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *SecretProcessesorInputConfigSettings) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *SecretProcessesorInputConfigSettings) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetPartitionFormat

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormat() string`

GetPartitionFormat returns the PartitionFormat field if non-nil, zero value otherwise.

### GetPartitionFormatOk

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatOk() (*string, bool)`

GetPartitionFormatOk returns a tuple with the PartitionFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartitionFormat

`func (o *SecretProcessesorInputConfigSettings) SetPartitionFormat(v string)`

SetPartitionFormat sets PartitionFormat field to given value.

### HasPartitionFormat

`func (o *SecretProcessesorInputConfigSettings) HasPartitionFormat() bool`

HasPartitionFormat returns a boolean if a field has been set.

### GetPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatTemplate() string`

GetPartitionFormatTemplate returns the PartitionFormatTemplate field if non-nil, zero value otherwise.

### GetPartitionFormatTemplateOk

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatTemplateOk() (*string, bool)`

GetPartitionFormatTemplateOk returns a tuple with the PartitionFormatTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) SetPartitionFormatTemplate(v string)`

SetPartitionFormatTemplate sets PartitionFormatTemplate field to given value.

### HasPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) HasPartitionFormatTemplate() bool`

HasPartitionFormatTemplate returns a boolean if a field has been set.

### GetPrefix

`func (o *SecretProcessesorInputConfigSettings) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *SecretProcessesorInputConfigSettings) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *SecretProcessesorInputConfigSettings) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *SecretProcessesorInputConfigSettings) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### GetRecordLocation

`func (o *SecretProcessesorInputConfigSettings) GetRecordLocation() string`

GetRecordLocation returns the RecordLocation field if non-nil, zero value otherwise.

### GetRecordLocationOk

`func (o *SecretProcessesorInputConfigSettings) GetRecordLocationOk() (*string, bool)`

GetRecordLocationOk returns a tuple with the RecordLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordLocation

`func (o *SecretProcessesorInputConfigSettings) SetRecordLocation(v string)`

SetRecordLocation sets RecordLocation field to given value.

### HasRecordLocation

`func (o *SecretProcessesorInputConfigSettings) HasRecordLocation() bool`

HasRecordLocation returns a boolean if a field has been set.

### GetRegion

`func (o *SecretProcessesorInputConfigSettings) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *SecretProcessesorInputConfigSettings) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *SecretProcessesorInputConfigSettings) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *SecretProcessesorInputConfigSettings) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) GetStorageAccountUrl() string`

GetStorageAccountUrl returns the StorageAccountUrl field if non-nil, zero value otherwise.

### GetStorageAccountUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetStorageAccountUrlOk() (*string, bool)`

GetStorageAccountUrlOk returns a tuple with the StorageAccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) SetStorageAccountUrl(v string)`

SetStorageAccountUrl sets StorageAccountUrl field to given value.

### HasStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) HasStorageAccountUrl() bool`

HasStorageAccountUrl returns a boolean if a field has been set.

### GetVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) GetVirtualNetworkName() string`

GetVirtualNetworkName returns the VirtualNetworkName field if non-nil, zero value otherwise.

### GetVirtualNetworkNameOk

`func (o *SecretProcessesorInputConfigSettings) GetVirtualNetworkNameOk() (*string, bool)`

GetVirtualNetworkNameOk returns a tuple with the VirtualNetworkName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) SetVirtualNetworkName(v string)`

SetVirtualNetworkName sets VirtualNetworkName field to given value.

### HasVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) HasVirtualNetworkName() bool`

HasVirtualNetworkName returns a boolean if a field has been set.

### GetAuthConfig

`func (o *SecretProcessesorInputConfigSettings) GetAuthConfig() GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthConfigOk() (*GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *SecretProcessesorInputConfigSettings) SetAuthConfig(v GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *SecretProcessesorInputConfigSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetScope

`func (o *SecretProcessesorInputConfigSettings) GetScope() GithubActionsWorkflowLogsWebhookScopeConfig`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *SecretProcessesorInputConfigSettings) GetScopeOk() (*GithubActionsWorkflowLogsWebhookScopeConfig, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *SecretProcessesorInputConfigSettings) SetScope(v GithubActionsWorkflowLogsWebhookScopeConfig)`

SetScope sets Scope field to given value.

### HasScope

`func (o *SecretProcessesorInputConfigSettings) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetWebhookSecret

`func (o *SecretProcessesorInputConfigSettings) GetWebhookSecret() ModelsSecret`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *SecretProcessesorInputConfigSettings) GetWebhookSecretOk() (*ModelsSecret, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *SecretProcessesorInputConfigSettings) SetWebhookSecret(v ModelsSecret)`

SetWebhookSecret sets WebhookSecret field to given value.


### GetAuthType

`func (o *SecretProcessesorInputConfigSettings) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *SecretProcessesorInputConfigSettings) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *SecretProcessesorInputConfigSettings) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetEmail

`func (o *SecretProcessesorInputConfigSettings) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SecretProcessesorInputConfigSettings) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SecretProcessesorInputConfigSettings) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *SecretProcessesorInputConfigSettings) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) GetIngestionDelay() int32`

GetIngestionDelay returns the IngestionDelay field if non-nil, zero value otherwise.

### GetIngestionDelayOk

`func (o *SecretProcessesorInputConfigSettings) GetIngestionDelayOk() (*int32, bool)`

GetIngestionDelayOk returns a tuple with the IngestionDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) SetIngestionDelay(v int32)`

SetIngestionDelay sets IngestionDelay field to given value.

### HasIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) HasIngestionDelay() bool`

HasIngestionDelay returns a boolean if a field has been set.

### GetQuery

`func (o *SecretProcessesorInputConfigSettings) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *SecretProcessesorInputConfigSettings) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *SecretProcessesorInputConfigSettings) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetWorkspaceId

`func (o *SecretProcessesorInputConfigSettings) GetWorkspaceId() string`

GetWorkspaceId returns the WorkspaceId field if non-nil, zero value otherwise.

### GetWorkspaceIdOk

`func (o *SecretProcessesorInputConfigSettings) GetWorkspaceIdOk() (*string, bool)`

GetWorkspaceIdOk returns a tuple with the WorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceId

`func (o *SecretProcessesorInputConfigSettings) SetWorkspaceId(v string)`

SetWorkspaceId sets WorkspaceId field to given value.


### GetLogType

`func (o *SecretProcessesorInputConfigSettings) GetLogType() string`

GetLogType returns the LogType field if non-nil, zero value otherwise.

### GetLogTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetLogTypeOk() (*string, bool)`

GetLogTypeOk returns a tuple with the LogType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogType

`func (o *SecretProcessesorInputConfigSettings) SetLogType(v string)`

SetLogType sets LogType field to given value.

### HasLogType

`func (o *SecretProcessesorInputConfigSettings) HasLogType() bool`

HasLogType returns a boolean if a field has been set.

### GetRate

`func (o *SecretProcessesorInputConfigSettings) GetRate() int32`

GetRate returns the Rate field if non-nil, zero value otherwise.

### GetRateOk

`func (o *SecretProcessesorInputConfigSettings) GetRateOk() (*int32, bool)`

GetRateOk returns a tuple with the Rate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRate

`func (o *SecretProcessesorInputConfigSettings) SetRate(v int32)`

SetRate sets Rate field to given value.

### HasRate

`func (o *SecretProcessesorInputConfigSettings) HasRate() bool`

HasRate returns a boolean if a field has been set.

### GetRecordType

`func (o *SecretProcessesorInputConfigSettings) GetRecordType() string`

GetRecordType returns the RecordType field if non-nil, zero value otherwise.

### GetRecordTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetRecordTypeOk() (*string, bool)`

GetRecordTypeOk returns a tuple with the RecordType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordType

`func (o *SecretProcessesorInputConfigSettings) SetRecordType(v string)`

SetRecordType sets RecordType field to given value.

### HasRecordType

`func (o *SecretProcessesorInputConfigSettings) HasRecordType() bool`

HasRecordType returns a boolean if a field has been set.

### GetCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) GetCustomTemplate() string`

GetCustomTemplate returns the CustomTemplate field if non-nil, zero value otherwise.

### GetCustomTemplateOk

`func (o *SecretProcessesorInputConfigSettings) GetCustomTemplateOk() (*string, bool)`

GetCustomTemplateOk returns a tuple with the CustomTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) SetCustomTemplate(v string)`

SetCustomTemplate sets CustomTemplate field to given value.

### HasCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) HasCustomTemplate() bool`

HasCustomTemplate returns a boolean if a field has been set.

### GetStoryId

`func (o *SecretProcessesorInputConfigSettings) GetStoryId() string`

GetStoryId returns the StoryId field if non-nil, zero value otherwise.

### GetStoryIdOk

`func (o *SecretProcessesorInputConfigSettings) GetStoryIdOk() (*string, bool)`

GetStoryIdOk returns a tuple with the StoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoryId

`func (o *SecretProcessesorInputConfigSettings) SetStoryId(v string)`

SetStoryId sets StoryId field to given value.

### HasStoryId

`func (o *SecretProcessesorInputConfigSettings) HasStoryId() bool`

HasStoryId returns a boolean if a field has been set.

### GetTeamId

`func (o *SecretProcessesorInputConfigSettings) GetTeamId() string`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *SecretProcessesorInputConfigSettings) GetTeamIdOk() (*string, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *SecretProcessesorInputConfigSettings) SetTeamId(v string)`

SetTeamId sets TeamId field to given value.

### HasTeamId

`func (o *SecretProcessesorInputConfigSettings) HasTeamId() bool`

HasTeamId returns a boolean if a field has been set.

### GetTenantUrl

`func (o *SecretProcessesorInputConfigSettings) GetTenantUrl() string`

GetTenantUrl returns the TenantUrl field if non-nil, zero value otherwise.

### GetTenantUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantUrlOk() (*string, bool)`

GetTenantUrlOk returns a tuple with the TenantUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantUrl

`func (o *SecretProcessesorInputConfigSettings) SetTenantUrl(v string)`

SetTenantUrl sets TenantUrl field to given value.


### GetAssetStatus

`func (o *SecretProcessesorInputConfigSettings) GetAssetStatus() []WizAssetStatus`

GetAssetStatus returns the AssetStatus field if non-nil, zero value otherwise.

### GetAssetStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetAssetStatusOk() (*[]WizAssetStatus, bool)`

GetAssetStatusOk returns a tuple with the AssetStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetStatus

`func (o *SecretProcessesorInputConfigSettings) SetAssetStatus(v []WizAssetStatus)`

SetAssetStatus sets AssetStatus field to given value.

### HasAssetStatus

`func (o *SecretProcessesorInputConfigSettings) HasAssetStatus() bool`

HasAssetStatus returns a boolean if a field has been set.

### GetAssetTypes

`func (o *SecretProcessesorInputConfigSettings) GetAssetTypes() []WizAssetType`

GetAssetTypes returns the AssetTypes field if non-nil, zero value otherwise.

### GetAssetTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetAssetTypesOk() (*[]WizAssetType, bool)`

GetAssetTypesOk returns a tuple with the AssetTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetTypes

`func (o *SecretProcessesorInputConfigSettings) SetAssetTypes(v []WizAssetType)`

SetAssetTypes sets AssetTypes field to given value.


### GetDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) GetDetectionMethod() []WizDetectionMethod`

GetDetectionMethod returns the DetectionMethod field if non-nil, zero value otherwise.

### GetDetectionMethodOk

`func (o *SecretProcessesorInputConfigSettings) GetDetectionMethodOk() (*[]WizDetectionMethod, bool)`

GetDetectionMethodOk returns a tuple with the DetectionMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) SetDetectionMethod(v []WizDetectionMethod)`

SetDetectionMethod sets DetectionMethod field to given value.

### HasDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) HasDetectionMethod() bool`

HasDetectionMethod returns a boolean if a field has been set.

### GetEndpointUrl

`func (o *SecretProcessesorInputConfigSettings) GetEndpointUrl() string`

GetEndpointUrl returns the EndpointUrl field if non-nil, zero value otherwise.

### GetEndpointUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetEndpointUrlOk() (*string, bool)`

GetEndpointUrlOk returns a tuple with the EndpointUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpointUrl

`func (o *SecretProcessesorInputConfigSettings) SetEndpointUrl(v string)`

SetEndpointUrl sets EndpointUrl field to given value.


### GetStatus

`func (o *SecretProcessesorInputConfigSettings) GetStatus() []WizStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetStatusOk() (*[]WizStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SecretProcessesorInputConfigSettings) SetStatus(v []WizStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *SecretProcessesorInputConfigSettings) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) GetVendorSeverity() []WizVendorSeverity`

GetVendorSeverity returns the VendorSeverity field if non-nil, zero value otherwise.

### GetVendorSeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetVendorSeverityOk() (*[]WizVendorSeverity, bool)`

GetVendorSeverityOk returns a tuple with the VendorSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) SetVendorSeverity(v []WizVendorSeverity)`

SetVendorSeverity sets VendorSeverity field to given value.

### HasVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) HasVendorSeverity() bool`

HasVendorSeverity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


