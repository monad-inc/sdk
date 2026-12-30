# TenableVulnerabilitiesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching vulnerabilities from. If not specified, only vulnerabilities found after the first sync are fetched. All syncs thereafter will have incremental data. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**States** | Pointer to **[]string** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. The state filter is applied independently of the export&#39;s indexed_at window, so without FIXED a finding that gets fixed simply stops appearing and the transition is never delivered. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewTenableVulnerabilitiesSettingsConfig

`func NewTenableVulnerabilitiesSettingsConfig() *TenableVulnerabilitiesSettingsConfig`

NewTenableVulnerabilitiesSettingsConfig instantiates a new TenableVulnerabilitiesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTenableVulnerabilitiesSettingsConfigWithDefaults

`func NewTenableVulnerabilitiesSettingsConfigWithDefaults() *TenableVulnerabilitiesSettingsConfig`

NewTenableVulnerabilitiesSettingsConfigWithDefaults instantiates a new TenableVulnerabilitiesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *TenableVulnerabilitiesSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *TenableVulnerabilitiesSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *TenableVulnerabilitiesSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *TenableVulnerabilitiesSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRateLimit

`func (o *TenableVulnerabilitiesSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *TenableVulnerabilitiesSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *TenableVulnerabilitiesSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *TenableVulnerabilitiesSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetStates

`func (o *TenableVulnerabilitiesSettingsConfig) GetStates() []string`

GetStates returns the States field if non-nil, zero value otherwise.

### GetStatesOk

`func (o *TenableVulnerabilitiesSettingsConfig) GetStatesOk() (*[]string, bool)`

GetStatesOk returns a tuple with the States field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStates

`func (o *TenableVulnerabilitiesSettingsConfig) SetStates(v []string)`

SetStates sets States field to given value.

### HasStates

`func (o *TenableVulnerabilitiesSettingsConfig) HasStates() bool`

HasStates returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *TenableVulnerabilitiesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *TenableVulnerabilitiesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *TenableVulnerabilitiesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *TenableVulnerabilitiesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


