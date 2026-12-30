# AzureBlobStorageQueueSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Compression** | **string** | Compression of the referenced blobs. | 
**Format** | **string** | File format of the referenced blobs. | 
**KeyFilter** | Pointer to [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**QueueUrl** | **string** | Full URL of the Storage Queue that Event Grid delivers BlobCreated events to, e.g. https://mystorageaccount.queue.core.windows.net/blob-events. | 
**RecordLocation** | Pointer to **string** | Record location within each parsed blob. JSON only; empty &#x3D; whole record. | [optional] 
**TenantId** | **string** | The Azure Entra ID tenant (directory) ID. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic data for testing, instead of connecting to a real data source. | [optional] 
**WithMetadata** | Pointer to **bool** | Whether to annotate each record with its source account/container/blob under &#x60;_monad_metadata&#x60;. | [optional] 

## Methods

### NewAzureBlobStorageQueueSettingsConfig

`func NewAzureBlobStorageQueueSettingsConfig(clientId ModelsSecret, clientSecret ModelsSecret, compression string, format string, queueUrl string, tenantId string, ) *AzureBlobStorageQueueSettingsConfig`

NewAzureBlobStorageQueueSettingsConfig instantiates a new AzureBlobStorageQueueSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureBlobStorageQueueSettingsConfigWithDefaults

`func NewAzureBlobStorageQueueSettingsConfigWithDefaults() *AzureBlobStorageQueueSettingsConfig`

NewAzureBlobStorageQueueSettingsConfigWithDefaults instantiates a new AzureBlobStorageQueueSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *AzureBlobStorageQueueSettingsConfig) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *AzureBlobStorageQueueSettingsConfig) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *AzureBlobStorageQueueSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *AzureBlobStorageQueueSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetCompression

`func (o *AzureBlobStorageQueueSettingsConfig) GetCompression() string`

GetCompression returns the Compression field if non-nil, zero value otherwise.

### GetCompressionOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetCompressionOk() (*string, bool)`

GetCompressionOk returns a tuple with the Compression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompression

`func (o *AzureBlobStorageQueueSettingsConfig) SetCompression(v string)`

SetCompression sets Compression field to given value.


### GetFormat

`func (o *AzureBlobStorageQueueSettingsConfig) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *AzureBlobStorageQueueSettingsConfig) SetFormat(v string)`

SetFormat sets Format field to given value.


### GetKeyFilter

`func (o *AzureBlobStorageQueueSettingsConfig) GetKeyFilter() KeyFilterKeyFilter`

GetKeyFilter returns the KeyFilter field if non-nil, zero value otherwise.

### GetKeyFilterOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetKeyFilterOk() (*KeyFilterKeyFilter, bool)`

GetKeyFilterOk returns a tuple with the KeyFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyFilter

`func (o *AzureBlobStorageQueueSettingsConfig) SetKeyFilter(v KeyFilterKeyFilter)`

SetKeyFilter sets KeyFilter field to given value.

### HasKeyFilter

`func (o *AzureBlobStorageQueueSettingsConfig) HasKeyFilter() bool`

HasKeyFilter returns a boolean if a field has been set.

### GetQueueUrl

`func (o *AzureBlobStorageQueueSettingsConfig) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *AzureBlobStorageQueueSettingsConfig) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.


### GetRecordLocation

`func (o *AzureBlobStorageQueueSettingsConfig) GetRecordLocation() string`

GetRecordLocation returns the RecordLocation field if non-nil, zero value otherwise.

### GetRecordLocationOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetRecordLocationOk() (*string, bool)`

GetRecordLocationOk returns a tuple with the RecordLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordLocation

`func (o *AzureBlobStorageQueueSettingsConfig) SetRecordLocation(v string)`

SetRecordLocation sets RecordLocation field to given value.

### HasRecordLocation

`func (o *AzureBlobStorageQueueSettingsConfig) HasRecordLocation() bool`

HasRecordLocation returns a boolean if a field has been set.

### GetTenantId

`func (o *AzureBlobStorageQueueSettingsConfig) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *AzureBlobStorageQueueSettingsConfig) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.


### GetUseSyntheticData

`func (o *AzureBlobStorageQueueSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AzureBlobStorageQueueSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AzureBlobStorageQueueSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetWithMetadata

`func (o *AzureBlobStorageQueueSettingsConfig) GetWithMetadata() bool`

GetWithMetadata returns the WithMetadata field if non-nil, zero value otherwise.

### GetWithMetadataOk

`func (o *AzureBlobStorageQueueSettingsConfig) GetWithMetadataOk() (*bool, bool)`

GetWithMetadataOk returns a tuple with the WithMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithMetadata

`func (o *AzureBlobStorageQueueSettingsConfig) SetWithMetadata(v bool)`

SetWithMetadata sets WithMetadata field to given value.

### HasWithMetadata

`func (o *AzureBlobStorageQueueSettingsConfig) HasWithMetadata() bool`

HasWithMetadata returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


