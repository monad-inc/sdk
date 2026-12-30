# AlienvaultOtxIndicatorsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | BackfillStartTime optionally bounds the initial full-fetch to a past RFC 3339 timestamp. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Types** | Pointer to **[]string** | Types restricts which indicator types are emitted; empty emits all types. | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData generates demo data instead of hitting the real OTX API. | [optional] 

## Methods

### NewAlienvaultOtxIndicatorsSettingsConfig

`func NewAlienvaultOtxIndicatorsSettingsConfig() *AlienvaultOtxIndicatorsSettingsConfig`

NewAlienvaultOtxIndicatorsSettingsConfig instantiates a new AlienvaultOtxIndicatorsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlienvaultOtxIndicatorsSettingsConfigWithDefaults

`func NewAlienvaultOtxIndicatorsSettingsConfigWithDefaults() *AlienvaultOtxIndicatorsSettingsConfig`

NewAlienvaultOtxIndicatorsSettingsConfigWithDefaults instantiates a new AlienvaultOtxIndicatorsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *AlienvaultOtxIndicatorsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *AlienvaultOtxIndicatorsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRateLimit

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *AlienvaultOtxIndicatorsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *AlienvaultOtxIndicatorsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetTypes

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetTypes() []string`

GetTypes returns the Types field if non-nil, zero value otherwise.

### GetTypesOk

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetTypesOk() (*[]string, bool)`

GetTypesOk returns a tuple with the Types field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTypes

`func (o *AlienvaultOtxIndicatorsSettingsConfig) SetTypes(v []string)`

SetTypes sets Types field to given value.

### HasTypes

`func (o *AlienvaultOtxIndicatorsSettingsConfig) HasTypes() bool`

HasTypes returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AlienvaultOtxIndicatorsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AlienvaultOtxIndicatorsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AlienvaultOtxIndicatorsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


