# NightfallConfigSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Start time for backfilling data | [optional] 
**EventStates** | Pointer to **[]string** | State of events, can be multiple | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewNightfallConfigSettings

`func NewNightfallConfigSettings() *NightfallConfigSettings`

NewNightfallConfigSettings instantiates a new NightfallConfigSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNightfallConfigSettingsWithDefaults

`func NewNightfallConfigSettingsWithDefaults() *NightfallConfigSettings`

NewNightfallConfigSettingsWithDefaults instantiates a new NightfallConfigSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *NightfallConfigSettings) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *NightfallConfigSettings) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *NightfallConfigSettings) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *NightfallConfigSettings) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetEventStates

`func (o *NightfallConfigSettings) GetEventStates() []string`

GetEventStates returns the EventStates field if non-nil, zero value otherwise.

### GetEventStatesOk

`func (o *NightfallConfigSettings) GetEventStatesOk() (*[]string, bool)`

GetEventStatesOk returns a tuple with the EventStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventStates

`func (o *NightfallConfigSettings) SetEventStates(v []string)`

SetEventStates sets EventStates field to given value.

### HasEventStates

`func (o *NightfallConfigSettings) HasEventStates() bool`

HasEventStates returns a boolean if a field has been set.

### GetRateLimit

`func (o *NightfallConfigSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *NightfallConfigSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *NightfallConfigSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *NightfallConfigSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *NightfallConfigSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *NightfallConfigSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *NightfallConfigSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *NightfallConfigSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


