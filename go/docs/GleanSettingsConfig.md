# GleanSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DisablePerUserInsight** | Pointer to **bool** | If true, suppresses the generation of per-user Insights in the response. Default is false. | [optional] 
**Instance** | Pointer to **string** | The Glean instance name (e.g. mycompany for mycompany-be.glean.com) | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewGleanSettingsConfig

`func NewGleanSettingsConfig() *GleanSettingsConfig`

NewGleanSettingsConfig instantiates a new GleanSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGleanSettingsConfigWithDefaults

`func NewGleanSettingsConfigWithDefaults() *GleanSettingsConfig`

NewGleanSettingsConfigWithDefaults instantiates a new GleanSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDisablePerUserInsight

`func (o *GleanSettingsConfig) GetDisablePerUserInsight() bool`

GetDisablePerUserInsight returns the DisablePerUserInsight field if non-nil, zero value otherwise.

### GetDisablePerUserInsightOk

`func (o *GleanSettingsConfig) GetDisablePerUserInsightOk() (*bool, bool)`

GetDisablePerUserInsightOk returns a tuple with the DisablePerUserInsight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisablePerUserInsight

`func (o *GleanSettingsConfig) SetDisablePerUserInsight(v bool)`

SetDisablePerUserInsight sets DisablePerUserInsight field to given value.

### HasDisablePerUserInsight

`func (o *GleanSettingsConfig) HasDisablePerUserInsight() bool`

HasDisablePerUserInsight returns a boolean if a field has been set.

### GetInstance

`func (o *GleanSettingsConfig) GetInstance() string`

GetInstance returns the Instance field if non-nil, zero value otherwise.

### GetInstanceOk

`func (o *GleanSettingsConfig) GetInstanceOk() (*string, bool)`

GetInstanceOk returns a tuple with the Instance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstance

`func (o *GleanSettingsConfig) SetInstance(v string)`

SetInstance sets Instance field to given value.

### HasInstance

`func (o *GleanSettingsConfig) HasInstance() bool`

HasInstance returns a boolean if a field has been set.

### GetRateLimit

`func (o *GleanSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *GleanSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *GleanSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *GleanSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *GleanSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *GleanSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *GleanSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *GleanSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


