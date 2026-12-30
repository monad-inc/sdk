# LansweeperVulnerabilitiesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | **string** | Cron expression defining how often the full vulnerability inventory is re-listed | 
**PersonalAccessToken** | [**ModelsSecret**](ModelsSecret.md) |  | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewLansweeperVulnerabilitiesSettingsConfig

`func NewLansweeperVulnerabilitiesSettingsConfig(cron string, personalAccessToken ModelsSecret, ) *LansweeperVulnerabilitiesSettingsConfig`

NewLansweeperVulnerabilitiesSettingsConfig instantiates a new LansweeperVulnerabilitiesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLansweeperVulnerabilitiesSettingsConfigWithDefaults

`func NewLansweeperVulnerabilitiesSettingsConfigWithDefaults() *LansweeperVulnerabilitiesSettingsConfig`

NewLansweeperVulnerabilitiesSettingsConfigWithDefaults instantiates a new LansweeperVulnerabilitiesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *LansweeperVulnerabilitiesSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetPersonalAccessToken

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetPersonalAccessToken() ModelsSecret`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetPersonalAccessTokenOk() (*ModelsSecret, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *LansweeperVulnerabilitiesSettingsConfig) SetPersonalAccessToken(v ModelsSecret)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.


### GetRateLimit

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *LansweeperVulnerabilitiesSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *LansweeperVulnerabilitiesSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *LansweeperVulnerabilitiesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *LansweeperVulnerabilitiesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *LansweeperVulnerabilitiesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


