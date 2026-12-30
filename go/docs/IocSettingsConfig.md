# IocSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. | [optional] 
**Format** | Pointer to **string** | Format is the output shape the API returns: json (native), stix (STIX 2.0 bundle), or stix-sentinel (Microsoft Sentinel envelope). Defaults to stix-sentinel. | [optional] 
**GtiScore** | Pointer to **int32** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Source** | Pointer to [**IocThreatListSource**](IocThreatListSource.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData generates demo data instead of hitting the real GTI API. | [optional] 

## Methods

### NewIocSettingsConfig

`func NewIocSettingsConfig(apiKey ModelsSecret, ) *IocSettingsConfig`

NewIocSettingsConfig instantiates a new IocSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIocSettingsConfigWithDefaults

`func NewIocSettingsConfigWithDefaults() *IocSettingsConfig`

NewIocSettingsConfigWithDefaults instantiates a new IocSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *IocSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *IocSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *IocSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetBackfillStartTime

`func (o *IocSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *IocSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *IocSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *IocSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetFormat

`func (o *IocSettingsConfig) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *IocSettingsConfig) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *IocSettingsConfig) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *IocSettingsConfig) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetGtiScore

`func (o *IocSettingsConfig) GetGtiScore() int32`

GetGtiScore returns the GtiScore field if non-nil, zero value otherwise.

### GetGtiScoreOk

`func (o *IocSettingsConfig) GetGtiScoreOk() (*int32, bool)`

GetGtiScoreOk returns a tuple with the GtiScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGtiScore

`func (o *IocSettingsConfig) SetGtiScore(v int32)`

SetGtiScore sets GtiScore field to given value.

### HasGtiScore

`func (o *IocSettingsConfig) HasGtiScore() bool`

HasGtiScore returns a boolean if a field has been set.

### GetRateLimit

`func (o *IocSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *IocSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *IocSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *IocSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSource

`func (o *IocSettingsConfig) GetSource() IocThreatListSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *IocSettingsConfig) GetSourceOk() (*IocThreatListSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *IocSettingsConfig) SetSource(v IocThreatListSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *IocSettingsConfig) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *IocSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IocSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IocSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IocSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


