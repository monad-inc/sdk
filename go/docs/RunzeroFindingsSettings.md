# RunzeroFindingsSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**Cron** | Pointer to **string** |  | [optional] 
**OrganizationId** | **string** |  | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewRunzeroFindingsSettings

`func NewRunzeroFindingsSettings(organizationId string, ) *RunzeroFindingsSettings`

NewRunzeroFindingsSettings instantiates a new RunzeroFindingsSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRunzeroFindingsSettingsWithDefaults

`func NewRunzeroFindingsSettingsWithDefaults() *RunzeroFindingsSettings`

NewRunzeroFindingsSettingsWithDefaults instantiates a new RunzeroFindingsSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *RunzeroFindingsSettings) GetAuthConfig() RunzeroAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *RunzeroFindingsSettings) GetAuthConfigOk() (*RunzeroAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *RunzeroFindingsSettings) SetAuthConfig(v RunzeroAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *RunzeroFindingsSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetCron

`func (o *RunzeroFindingsSettings) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *RunzeroFindingsSettings) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *RunzeroFindingsSettings) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *RunzeroFindingsSettings) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetOrganizationId

`func (o *RunzeroFindingsSettings) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *RunzeroFindingsSettings) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *RunzeroFindingsSettings) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRateLimit

`func (o *RunzeroFindingsSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *RunzeroFindingsSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *RunzeroFindingsSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *RunzeroFindingsSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *RunzeroFindingsSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *RunzeroFindingsSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *RunzeroFindingsSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *RunzeroFindingsSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


