# RunzeroVulnerabilitiesSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**OrganizationId** | **string** |  | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewRunzeroVulnerabilitiesSettings

`func NewRunzeroVulnerabilitiesSettings(organizationId string, ) *RunzeroVulnerabilitiesSettings`

NewRunzeroVulnerabilitiesSettings instantiates a new RunzeroVulnerabilitiesSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRunzeroVulnerabilitiesSettingsWithDefaults

`func NewRunzeroVulnerabilitiesSettingsWithDefaults() *RunzeroVulnerabilitiesSettings`

NewRunzeroVulnerabilitiesSettingsWithDefaults instantiates a new RunzeroVulnerabilitiesSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *RunzeroVulnerabilitiesSettings) GetAuthConfig() RunzeroAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *RunzeroVulnerabilitiesSettings) GetAuthConfigOk() (*RunzeroAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *RunzeroVulnerabilitiesSettings) SetAuthConfig(v RunzeroAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *RunzeroVulnerabilitiesSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetOrganizationId

`func (o *RunzeroVulnerabilitiesSettings) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *RunzeroVulnerabilitiesSettings) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *RunzeroVulnerabilitiesSettings) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRateLimit

`func (o *RunzeroVulnerabilitiesSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *RunzeroVulnerabilitiesSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *RunzeroVulnerabilitiesSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *RunzeroVulnerabilitiesSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *RunzeroVulnerabilitiesSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *RunzeroVulnerabilitiesSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *RunzeroVulnerabilitiesSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *RunzeroVulnerabilitiesSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


