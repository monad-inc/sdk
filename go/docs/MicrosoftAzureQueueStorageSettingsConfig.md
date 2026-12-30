# MicrosoftAzureQueueStorageSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountName** | Pointer to **string** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). | [optional] 
**DecodeBase64Messages** | Pointer to **bool** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. | [optional] 
**QueueName** | Pointer to **string** | Queue name to consume from. | [optional] 
**TenantId** | Pointer to **string** | The Azure Entra ID tenant (directory) ID. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic data for testing, instead of connecting to a real data source. | [optional] 
**VisibilityTimeoutSeconds** | Pointer to **int32** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. | [optional] 

## Methods

### NewMicrosoftAzureQueueStorageSettingsConfig

`func NewMicrosoftAzureQueueStorageSettingsConfig() *MicrosoftAzureQueueStorageSettingsConfig`

NewMicrosoftAzureQueueStorageSettingsConfig instantiates a new MicrosoftAzureQueueStorageSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMicrosoftAzureQueueStorageSettingsConfigWithDefaults

`func NewMicrosoftAzureQueueStorageSettingsConfigWithDefaults() *MicrosoftAzureQueueStorageSettingsConfig`

NewMicrosoftAzureQueueStorageSettingsConfigWithDefaults instantiates a new MicrosoftAzureQueueStorageSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetAccountName() string`

GetAccountName returns the AccountName field if non-nil, zero value otherwise.

### GetAccountNameOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetAccountNameOk() (*string, bool)`

GetAccountNameOk returns a tuple with the AccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetAccountName(v string)`

SetAccountName sets AccountName field to given value.

### HasAccountName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasAccountName() bool`

HasAccountName returns a boolean if a field has been set.

### GetDecodeBase64Messages

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetDecodeBase64Messages() bool`

GetDecodeBase64Messages returns the DecodeBase64Messages field if non-nil, zero value otherwise.

### GetDecodeBase64MessagesOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetDecodeBase64MessagesOk() (*bool, bool)`

GetDecodeBase64MessagesOk returns a tuple with the DecodeBase64Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecodeBase64Messages

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetDecodeBase64Messages(v bool)`

SetDecodeBase64Messages sets DecodeBase64Messages field to given value.

### HasDecodeBase64Messages

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasDecodeBase64Messages() bool`

HasDecodeBase64Messages returns a boolean if a field has been set.

### GetQueueName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetQueueName() string`

GetQueueName returns the QueueName field if non-nil, zero value otherwise.

### GetQueueNameOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetQueueNameOk() (*string, bool)`

GetQueueNameOk returns a tuple with the QueueName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetQueueName(v string)`

SetQueueName sets QueueName field to given value.

### HasQueueName

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasQueueName() bool`

HasQueueName returns a boolean if a field has been set.

### GetTenantId

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.

### HasTenantId

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasTenantId() bool`

HasTenantId returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetVisibilityTimeoutSeconds

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetVisibilityTimeoutSeconds() int32`

GetVisibilityTimeoutSeconds returns the VisibilityTimeoutSeconds field if non-nil, zero value otherwise.

### GetVisibilityTimeoutSecondsOk

`func (o *MicrosoftAzureQueueStorageSettingsConfig) GetVisibilityTimeoutSecondsOk() (*int32, bool)`

GetVisibilityTimeoutSecondsOk returns a tuple with the VisibilityTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTimeoutSeconds

`func (o *MicrosoftAzureQueueStorageSettingsConfig) SetVisibilityTimeoutSeconds(v int32)`

SetVisibilityTimeoutSeconds sets VisibilityTimeoutSeconds field to given value.

### HasVisibilityTimeoutSeconds

`func (o *MicrosoftAzureQueueStorageSettingsConfig) HasVisibilityTimeoutSeconds() bool`

HasVisibilityTimeoutSeconds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


