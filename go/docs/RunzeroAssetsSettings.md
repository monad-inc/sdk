# RunzeroAssetsSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**Cron** | **string** |  | 
**OrganizationId** | **string** |  | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewRunzeroAssetsSettings

`func NewRunzeroAssetsSettings(cron string, organizationId string, ) *RunzeroAssetsSettings`

NewRunzeroAssetsSettings instantiates a new RunzeroAssetsSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRunzeroAssetsSettingsWithDefaults

`func NewRunzeroAssetsSettingsWithDefaults() *RunzeroAssetsSettings`

NewRunzeroAssetsSettingsWithDefaults instantiates a new RunzeroAssetsSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *RunzeroAssetsSettings) GetAuthConfig() RunzeroAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *RunzeroAssetsSettings) GetAuthConfigOk() (*RunzeroAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *RunzeroAssetsSettings) SetAuthConfig(v RunzeroAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *RunzeroAssetsSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetCron

`func (o *RunzeroAssetsSettings) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *RunzeroAssetsSettings) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *RunzeroAssetsSettings) SetCron(v string)`

SetCron sets Cron field to given value.


### GetOrganizationId

`func (o *RunzeroAssetsSettings) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *RunzeroAssetsSettings) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *RunzeroAssetsSettings) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRateLimit

`func (o *RunzeroAssetsSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *RunzeroAssetsSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *RunzeroAssetsSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *RunzeroAssetsSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *RunzeroAssetsSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *RunzeroAssetsSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *RunzeroAssetsSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *RunzeroAssetsSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


