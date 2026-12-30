# MethodFinancialAccountsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountType** | Pointer to **string** | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. | [optional] 
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Cron** | **string** | Cron expression controlling how often the snapshot runs. Drives the pipeline schedule and enables cross-run dedup for this cron input. | 
**Environment** | Pointer to **string** | Method environment to connect to: production, sandbox, or development. | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Methods

### NewMethodFinancialAccountsSettingsConfig

`func NewMethodFinancialAccountsSettingsConfig(apiKey ModelsSecret, cron string, ) *MethodFinancialAccountsSettingsConfig`

NewMethodFinancialAccountsSettingsConfig instantiates a new MethodFinancialAccountsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMethodFinancialAccountsSettingsConfigWithDefaults

`func NewMethodFinancialAccountsSettingsConfigWithDefaults() *MethodFinancialAccountsSettingsConfig`

NewMethodFinancialAccountsSettingsConfigWithDefaults instantiates a new MethodFinancialAccountsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountType

`func (o *MethodFinancialAccountsSettingsConfig) GetAccountType() string`

GetAccountType returns the AccountType field if non-nil, zero value otherwise.

### GetAccountTypeOk

`func (o *MethodFinancialAccountsSettingsConfig) GetAccountTypeOk() (*string, bool)`

GetAccountTypeOk returns a tuple with the AccountType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountType

`func (o *MethodFinancialAccountsSettingsConfig) SetAccountType(v string)`

SetAccountType sets AccountType field to given value.

### HasAccountType

`func (o *MethodFinancialAccountsSettingsConfig) HasAccountType() bool`

HasAccountType returns a boolean if a field has been set.

### GetApiKey

`func (o *MethodFinancialAccountsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *MethodFinancialAccountsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *MethodFinancialAccountsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetCron

`func (o *MethodFinancialAccountsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *MethodFinancialAccountsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *MethodFinancialAccountsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetEnvironment

`func (o *MethodFinancialAccountsSettingsConfig) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *MethodFinancialAccountsSettingsConfig) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *MethodFinancialAccountsSettingsConfig) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *MethodFinancialAccountsSettingsConfig) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *MethodFinancialAccountsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *MethodFinancialAccountsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *MethodFinancialAccountsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *MethodFinancialAccountsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


