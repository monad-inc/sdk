# OpenctiIndicatorsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Backfill start time in RFC3339 format. | [optional] 
**Confidence** | Pointer to **int32** | Minimum confidence score for indicators (0-100). Defaults to 50. | [optional] 
**EndpointUrl** | Pointer to **string** | OpenCTI instance base URL (e.g. https://opencti.example.com). | [optional] 
**FilterMode** | Pointer to **string** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. | [optional] 
**PatternType** | Pointer to **string** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewOpenctiIndicatorsSettingsConfig

`func NewOpenctiIndicatorsSettingsConfig() *OpenctiIndicatorsSettingsConfig`

NewOpenctiIndicatorsSettingsConfig instantiates a new OpenctiIndicatorsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpenctiIndicatorsSettingsConfigWithDefaults

`func NewOpenctiIndicatorsSettingsConfigWithDefaults() *OpenctiIndicatorsSettingsConfig`

NewOpenctiIndicatorsSettingsConfigWithDefaults instantiates a new OpenctiIndicatorsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *OpenctiIndicatorsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *OpenctiIndicatorsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *OpenctiIndicatorsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *OpenctiIndicatorsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetConfidence

`func (o *OpenctiIndicatorsSettingsConfig) GetConfidence() int32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *OpenctiIndicatorsSettingsConfig) GetConfidenceOk() (*int32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *OpenctiIndicatorsSettingsConfig) SetConfidence(v int32)`

SetConfidence sets Confidence field to given value.

### HasConfidence

`func (o *OpenctiIndicatorsSettingsConfig) HasConfidence() bool`

HasConfidence returns a boolean if a field has been set.

### GetEndpointUrl

`func (o *OpenctiIndicatorsSettingsConfig) GetEndpointUrl() string`

GetEndpointUrl returns the EndpointUrl field if non-nil, zero value otherwise.

### GetEndpointUrlOk

`func (o *OpenctiIndicatorsSettingsConfig) GetEndpointUrlOk() (*string, bool)`

GetEndpointUrlOk returns a tuple with the EndpointUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpointUrl

`func (o *OpenctiIndicatorsSettingsConfig) SetEndpointUrl(v string)`

SetEndpointUrl sets EndpointUrl field to given value.

### HasEndpointUrl

`func (o *OpenctiIndicatorsSettingsConfig) HasEndpointUrl() bool`

HasEndpointUrl returns a boolean if a field has been set.

### GetFilterMode

`func (o *OpenctiIndicatorsSettingsConfig) GetFilterMode() string`

GetFilterMode returns the FilterMode field if non-nil, zero value otherwise.

### GetFilterModeOk

`func (o *OpenctiIndicatorsSettingsConfig) GetFilterModeOk() (*string, bool)`

GetFilterModeOk returns a tuple with the FilterMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterMode

`func (o *OpenctiIndicatorsSettingsConfig) SetFilterMode(v string)`

SetFilterMode sets FilterMode field to given value.

### HasFilterMode

`func (o *OpenctiIndicatorsSettingsConfig) HasFilterMode() bool`

HasFilterMode returns a boolean if a field has been set.

### GetPatternType

`func (o *OpenctiIndicatorsSettingsConfig) GetPatternType() string`

GetPatternType returns the PatternType field if non-nil, zero value otherwise.

### GetPatternTypeOk

`func (o *OpenctiIndicatorsSettingsConfig) GetPatternTypeOk() (*string, bool)`

GetPatternTypeOk returns a tuple with the PatternType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatternType

`func (o *OpenctiIndicatorsSettingsConfig) SetPatternType(v string)`

SetPatternType sets PatternType field to given value.

### HasPatternType

`func (o *OpenctiIndicatorsSettingsConfig) HasPatternType() bool`

HasPatternType returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *OpenctiIndicatorsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *OpenctiIndicatorsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *OpenctiIndicatorsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *OpenctiIndicatorsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


