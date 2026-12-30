# NistCveSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**BackfillStartTime** | Pointer to **string** | The date to start fetching modified CVEs from (RFC 3339). If unset, the input starts from the time of its first run and only pulls CVEs modified going forward. | [optional] 
**CvssV3Severity** | Pointer to [**NistCVSSV3Severity**](NistCVSSV3Severity.md) |  | [optional] 
**NoRejected** | Pointer to **bool** | When true, exclude CVEs that are in the Rejected state. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewNistCveSettingsConfig

`func NewNistCveSettingsConfig() *NistCveSettingsConfig`

NewNistCveSettingsConfig instantiates a new NistCveSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNistCveSettingsConfigWithDefaults

`func NewNistCveSettingsConfigWithDefaults() *NistCveSettingsConfig`

NewNistCveSettingsConfigWithDefaults instantiates a new NistCveSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *NistCveSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *NistCveSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *NistCveSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *NistCveSettingsConfig) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *NistCveSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *NistCveSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *NistCveSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *NistCveSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetCvssV3Severity

`func (o *NistCveSettingsConfig) GetCvssV3Severity() NistCVSSV3Severity`

GetCvssV3Severity returns the CvssV3Severity field if non-nil, zero value otherwise.

### GetCvssV3SeverityOk

`func (o *NistCveSettingsConfig) GetCvssV3SeverityOk() (*NistCVSSV3Severity, bool)`

GetCvssV3SeverityOk returns a tuple with the CvssV3Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCvssV3Severity

`func (o *NistCveSettingsConfig) SetCvssV3Severity(v NistCVSSV3Severity)`

SetCvssV3Severity sets CvssV3Severity field to given value.

### HasCvssV3Severity

`func (o *NistCveSettingsConfig) HasCvssV3Severity() bool`

HasCvssV3Severity returns a boolean if a field has been set.

### GetNoRejected

`func (o *NistCveSettingsConfig) GetNoRejected() bool`

GetNoRejected returns the NoRejected field if non-nil, zero value otherwise.

### GetNoRejectedOk

`func (o *NistCveSettingsConfig) GetNoRejectedOk() (*bool, bool)`

GetNoRejectedOk returns a tuple with the NoRejected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoRejected

`func (o *NistCveSettingsConfig) SetNoRejected(v bool)`

SetNoRejected sets NoRejected field to given value.

### HasNoRejected

`func (o *NistCveSettingsConfig) HasNoRejected() bool`

HasNoRejected returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *NistCveSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *NistCveSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *NistCveSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *NistCveSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


