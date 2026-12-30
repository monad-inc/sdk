# ProwlerComplianceOverviewSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | **string** | Cron string for scheduling the ingest of your input | 
**ProviderAlias** | **string** | Alias of the Prowler provider to trigger a scan for. This is the alias you set when adding the provider in the Prowler UI. | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewProwlerComplianceOverviewSettingsConfig

`func NewProwlerComplianceOverviewSettingsConfig(cron string, providerAlias string, ) *ProwlerComplianceOverviewSettingsConfig`

NewProwlerComplianceOverviewSettingsConfig instantiates a new ProwlerComplianceOverviewSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProwlerComplianceOverviewSettingsConfigWithDefaults

`func NewProwlerComplianceOverviewSettingsConfigWithDefaults() *ProwlerComplianceOverviewSettingsConfig`

NewProwlerComplianceOverviewSettingsConfigWithDefaults instantiates a new ProwlerComplianceOverviewSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *ProwlerComplianceOverviewSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *ProwlerComplianceOverviewSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *ProwlerComplianceOverviewSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetProviderAlias

`func (o *ProwlerComplianceOverviewSettingsConfig) GetProviderAlias() string`

GetProviderAlias returns the ProviderAlias field if non-nil, zero value otherwise.

### GetProviderAliasOk

`func (o *ProwlerComplianceOverviewSettingsConfig) GetProviderAliasOk() (*string, bool)`

GetProviderAliasOk returns a tuple with the ProviderAlias field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderAlias

`func (o *ProwlerComplianceOverviewSettingsConfig) SetProviderAlias(v string)`

SetProviderAlias sets ProviderAlias field to given value.


### GetRateLimit

`func (o *ProwlerComplianceOverviewSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *ProwlerComplianceOverviewSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *ProwlerComplianceOverviewSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *ProwlerComplianceOverviewSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *ProwlerComplianceOverviewSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ProwlerComplianceOverviewSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ProwlerComplianceOverviewSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ProwlerComplianceOverviewSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


