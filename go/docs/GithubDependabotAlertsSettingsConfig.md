# GithubDependabotAlertsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | Pointer to **string** | Cron expression for scheduling the input. | [optional] 
**PersonalAccessToken** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Severity** | Pointer to **[]string** | Filter alerts by severity. | [optional] 
**Source** | Pointer to [**GithubDependabotAlertsSourceConfig**](GithubDependabotAlertsSourceConfig.md) |  | [optional] 
**State** | Pointer to **[]string** | Filter alerts by state. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewGithubDependabotAlertsSettingsConfig

`func NewGithubDependabotAlertsSettingsConfig() *GithubDependabotAlertsSettingsConfig`

NewGithubDependabotAlertsSettingsConfig instantiates a new GithubDependabotAlertsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGithubDependabotAlertsSettingsConfigWithDefaults

`func NewGithubDependabotAlertsSettingsConfigWithDefaults() *GithubDependabotAlertsSettingsConfig`

NewGithubDependabotAlertsSettingsConfigWithDefaults instantiates a new GithubDependabotAlertsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *GithubDependabotAlertsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *GithubDependabotAlertsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *GithubDependabotAlertsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *GithubDependabotAlertsSettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetPersonalAccessToken

`func (o *GithubDependabotAlertsSettingsConfig) GetPersonalAccessToken() ModelsSecret`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *GithubDependabotAlertsSettingsConfig) GetPersonalAccessTokenOk() (*ModelsSecret, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *GithubDependabotAlertsSettingsConfig) SetPersonalAccessToken(v ModelsSecret)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.

### HasPersonalAccessToken

`func (o *GithubDependabotAlertsSettingsConfig) HasPersonalAccessToken() bool`

HasPersonalAccessToken returns a boolean if a field has been set.

### GetRateLimit

`func (o *GithubDependabotAlertsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *GithubDependabotAlertsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *GithubDependabotAlertsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *GithubDependabotAlertsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSeverity

`func (o *GithubDependabotAlertsSettingsConfig) GetSeverity() []string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *GithubDependabotAlertsSettingsConfig) GetSeverityOk() (*[]string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *GithubDependabotAlertsSettingsConfig) SetSeverity(v []string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *GithubDependabotAlertsSettingsConfig) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetSource

`func (o *GithubDependabotAlertsSettingsConfig) GetSource() GithubDependabotAlertsSourceConfig`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *GithubDependabotAlertsSettingsConfig) GetSourceOk() (*GithubDependabotAlertsSourceConfig, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *GithubDependabotAlertsSettingsConfig) SetSource(v GithubDependabotAlertsSourceConfig)`

SetSource sets Source field to given value.

### HasSource

`func (o *GithubDependabotAlertsSettingsConfig) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetState

`func (o *GithubDependabotAlertsSettingsConfig) GetState() []string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *GithubDependabotAlertsSettingsConfig) GetStateOk() (*[]string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *GithubDependabotAlertsSettingsConfig) SetState(v []string)`

SetState sets State field to given value.

### HasState

`func (o *GithubDependabotAlertsSettingsConfig) HasState() bool`

HasState returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *GithubDependabotAlertsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *GithubDependabotAlertsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *GithubDependabotAlertsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *GithubDependabotAlertsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


