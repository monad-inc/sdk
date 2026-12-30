# SplunkEnterpriseSearchResultsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | Pointer to **string** | Cron expression for scheduling the ingest | [optional] 
**Host** | Pointer to **string** | Splunk Cloud hostname (e.g., myinstance.splunkcloud.com). Do not include the scheme or port. | [optional] 
**Port** | Pointer to **int32** | REST API port (default 8089) | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SavedSearchNames** | Pointer to **[]string** | Names of saved searches to ingest results for. | [optional] 

## Methods

### NewSplunkEnterpriseSearchResultsSettingsConfig

`func NewSplunkEnterpriseSearchResultsSettingsConfig() *SplunkEnterpriseSearchResultsSettingsConfig`

NewSplunkEnterpriseSearchResultsSettingsConfig instantiates a new SplunkEnterpriseSearchResultsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSplunkEnterpriseSearchResultsSettingsConfigWithDefaults

`func NewSplunkEnterpriseSearchResultsSettingsConfigWithDefaults() *SplunkEnterpriseSearchResultsSettingsConfig`

NewSplunkEnterpriseSearchResultsSettingsConfigWithDefaults instantiates a new SplunkEnterpriseSearchResultsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetHost

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetPort

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetRateLimit

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSavedSearchNames

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetSavedSearchNames() []string`

GetSavedSearchNames returns the SavedSearchNames field if non-nil, zero value otherwise.

### GetSavedSearchNamesOk

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) GetSavedSearchNamesOk() (*[]string, bool)`

GetSavedSearchNamesOk returns a tuple with the SavedSearchNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSavedSearchNames

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) SetSavedSearchNames(v []string)`

SetSavedSearchNames sets SavedSearchNames field to given value.

### HasSavedSearchNames

`func (o *SplunkEnterpriseSearchResultsSettingsConfig) HasSavedSearchNames() bool`

HasSavedSearchNames returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


