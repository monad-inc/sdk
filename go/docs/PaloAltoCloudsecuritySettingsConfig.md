# PaloAltoCloudsecuritySettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, collection starts from now and does not look back. All syncs thereafter are incremental. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Url** | **string** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewPaloAltoCloudsecuritySettingsConfig

`func NewPaloAltoCloudsecuritySettingsConfig(url string, ) *PaloAltoCloudsecuritySettingsConfig`

NewPaloAltoCloudsecuritySettingsConfig instantiates a new PaloAltoCloudsecuritySettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaloAltoCloudsecuritySettingsConfigWithDefaults

`func NewPaloAltoCloudsecuritySettingsConfigWithDefaults() *PaloAltoCloudsecuritySettingsConfig`

NewPaloAltoCloudsecuritySettingsConfigWithDefaults instantiates a new PaloAltoCloudsecuritySettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *PaloAltoCloudsecuritySettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *PaloAltoCloudsecuritySettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *PaloAltoCloudsecuritySettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *PaloAltoCloudsecuritySettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRateLimit

`func (o *PaloAltoCloudsecuritySettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *PaloAltoCloudsecuritySettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *PaloAltoCloudsecuritySettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *PaloAltoCloudsecuritySettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUrl

`func (o *PaloAltoCloudsecuritySettingsConfig) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PaloAltoCloudsecuritySettingsConfig) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PaloAltoCloudsecuritySettingsConfig) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetUseSyntheticData

`func (o *PaloAltoCloudsecuritySettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *PaloAltoCloudsecuritySettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *PaloAltoCloudsecuritySettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *PaloAltoCloudsecuritySettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


