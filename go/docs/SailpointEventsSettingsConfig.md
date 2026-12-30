# SailpointEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from | [optional] 
**CloudType** | Pointer to **string** | Which SailPoint cloud your tenant is hosted in. Defaults to Commercial. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SearchDelayMinutes** | Pointer to **int32** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. | [optional] 
**Tenant** | **string** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewSailpointEventsSettingsConfig

`func NewSailpointEventsSettingsConfig(authentication SailpointEventsAuthConfig, tenant string, ) *SailpointEventsSettingsConfig`

NewSailpointEventsSettingsConfig instantiates a new SailpointEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSailpointEventsSettingsConfigWithDefaults

`func NewSailpointEventsSettingsConfigWithDefaults() *SailpointEventsSettingsConfig`

NewSailpointEventsSettingsConfigWithDefaults instantiates a new SailpointEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthentication

`func (o *SailpointEventsSettingsConfig) GetAuthentication() SailpointEventsAuthConfig`

GetAuthentication returns the Authentication field if non-nil, zero value otherwise.

### GetAuthenticationOk

`func (o *SailpointEventsSettingsConfig) GetAuthenticationOk() (*SailpointEventsAuthConfig, bool)`

GetAuthenticationOk returns a tuple with the Authentication field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthentication

`func (o *SailpointEventsSettingsConfig) SetAuthentication(v SailpointEventsAuthConfig)`

SetAuthentication sets Authentication field to given value.


### GetBackfillStartTime

`func (o *SailpointEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *SailpointEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *SailpointEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *SailpointEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetCloudType

`func (o *SailpointEventsSettingsConfig) GetCloudType() string`

GetCloudType returns the CloudType field if non-nil, zero value otherwise.

### GetCloudTypeOk

`func (o *SailpointEventsSettingsConfig) GetCloudTypeOk() (*string, bool)`

GetCloudTypeOk returns a tuple with the CloudType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudType

`func (o *SailpointEventsSettingsConfig) SetCloudType(v string)`

SetCloudType sets CloudType field to given value.

### HasCloudType

`func (o *SailpointEventsSettingsConfig) HasCloudType() bool`

HasCloudType returns a boolean if a field has been set.

### GetRateLimit

`func (o *SailpointEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SailpointEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SailpointEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SailpointEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSearchDelayMinutes

`func (o *SailpointEventsSettingsConfig) GetSearchDelayMinutes() int32`

GetSearchDelayMinutes returns the SearchDelayMinutes field if non-nil, zero value otherwise.

### GetSearchDelayMinutesOk

`func (o *SailpointEventsSettingsConfig) GetSearchDelayMinutesOk() (*int32, bool)`

GetSearchDelayMinutesOk returns a tuple with the SearchDelayMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchDelayMinutes

`func (o *SailpointEventsSettingsConfig) SetSearchDelayMinutes(v int32)`

SetSearchDelayMinutes sets SearchDelayMinutes field to given value.

### HasSearchDelayMinutes

`func (o *SailpointEventsSettingsConfig) HasSearchDelayMinutes() bool`

HasSearchDelayMinutes returns a boolean if a field has been set.

### GetTenant

`func (o *SailpointEventsSettingsConfig) GetTenant() string`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *SailpointEventsSettingsConfig) GetTenantOk() (*string, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *SailpointEventsSettingsConfig) SetTenant(v string)`

SetTenant sets Tenant field to given value.


### GetUseSyntheticData

`func (o *SailpointEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *SailpointEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *SailpointEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *SailpointEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


