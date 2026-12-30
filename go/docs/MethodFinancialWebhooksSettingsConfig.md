# MethodFinancialWebhooksSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Cron** | **string** | Cron expression controlling how often the snapshot runs. | 
**Environment** | Pointer to **string** | Method environment to connect to: production, sandbox, or development; empty means production. | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Methods

### NewMethodFinancialWebhooksSettingsConfig

`func NewMethodFinancialWebhooksSettingsConfig(apiKey ModelsSecret, cron string, ) *MethodFinancialWebhooksSettingsConfig`

NewMethodFinancialWebhooksSettingsConfig instantiates a new MethodFinancialWebhooksSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMethodFinancialWebhooksSettingsConfigWithDefaults

`func NewMethodFinancialWebhooksSettingsConfigWithDefaults() *MethodFinancialWebhooksSettingsConfig`

NewMethodFinancialWebhooksSettingsConfigWithDefaults instantiates a new MethodFinancialWebhooksSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *MethodFinancialWebhooksSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *MethodFinancialWebhooksSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *MethodFinancialWebhooksSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetCron

`func (o *MethodFinancialWebhooksSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *MethodFinancialWebhooksSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *MethodFinancialWebhooksSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetEnvironment

`func (o *MethodFinancialWebhooksSettingsConfig) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *MethodFinancialWebhooksSettingsConfig) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *MethodFinancialWebhooksSettingsConfig) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *MethodFinancialWebhooksSettingsConfig) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *MethodFinancialWebhooksSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *MethodFinancialWebhooksSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *MethodFinancialWebhooksSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *MethodFinancialWebhooksSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


