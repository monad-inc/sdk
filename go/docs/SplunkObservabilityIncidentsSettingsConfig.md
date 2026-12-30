# SplunkObservabilityIncidentsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | Pointer to **string** | Cron is the schedule for running the input. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Realm** | Pointer to **string** | Realm is the Splunk Observability Cloud realm (e.g., us0, us1, eu0). | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData enables synthetic demo data generation for testing. | [optional] 

## Methods

### NewSplunkObservabilityIncidentsSettingsConfig

`func NewSplunkObservabilityIncidentsSettingsConfig() *SplunkObservabilityIncidentsSettingsConfig`

NewSplunkObservabilityIncidentsSettingsConfig instantiates a new SplunkObservabilityIncidentsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSplunkObservabilityIncidentsSettingsConfigWithDefaults

`func NewSplunkObservabilityIncidentsSettingsConfigWithDefaults() *SplunkObservabilityIncidentsSettingsConfig`

NewSplunkObservabilityIncidentsSettingsConfigWithDefaults instantiates a new SplunkObservabilityIncidentsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *SplunkObservabilityIncidentsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *SplunkObservabilityIncidentsSettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetRateLimit

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SplunkObservabilityIncidentsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SplunkObservabilityIncidentsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetRealm

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetRealm() string`

GetRealm returns the Realm field if non-nil, zero value otherwise.

### GetRealmOk

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetRealmOk() (*string, bool)`

GetRealmOk returns a tuple with the Realm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRealm

`func (o *SplunkObservabilityIncidentsSettingsConfig) SetRealm(v string)`

SetRealm sets Realm field to given value.

### HasRealm

`func (o *SplunkObservabilityIncidentsSettingsConfig) HasRealm() bool`

HasRealm returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *SplunkObservabilityIncidentsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *SplunkObservabilityIncidentsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *SplunkObservabilityIncidentsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


