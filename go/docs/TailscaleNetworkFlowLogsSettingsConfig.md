# TailscaleNetworkFlowLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from, up to a maximum lookback of 30 days (Tailscale&#39;s retention limit); older values are clamped to 30 days ago. If not specified, no past records are fetched and syncing starts from the current time. All syncs thereafter are incremental. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**TailnetId** | Pointer to **string** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewTailscaleNetworkFlowLogsSettingsConfig

`func NewTailscaleNetworkFlowLogsSettingsConfig() *TailscaleNetworkFlowLogsSettingsConfig`

NewTailscaleNetworkFlowLogsSettingsConfig instantiates a new TailscaleNetworkFlowLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTailscaleNetworkFlowLogsSettingsConfigWithDefaults

`func NewTailscaleNetworkFlowLogsSettingsConfigWithDefaults() *TailscaleNetworkFlowLogsSettingsConfig`

NewTailscaleNetworkFlowLogsSettingsConfigWithDefaults instantiates a new TailscaleNetworkFlowLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *TailscaleNetworkFlowLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *TailscaleNetworkFlowLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRateLimit

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *TailscaleNetworkFlowLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *TailscaleNetworkFlowLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetTailnetId

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetTailnetId() string`

GetTailnetId returns the TailnetId field if non-nil, zero value otherwise.

### GetTailnetIdOk

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetTailnetIdOk() (*string, bool)`

GetTailnetIdOk returns a tuple with the TailnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTailnetId

`func (o *TailscaleNetworkFlowLogsSettingsConfig) SetTailnetId(v string)`

SetTailnetId sets TailnetId field to given value.

### HasTailnetId

`func (o *TailscaleNetworkFlowLogsSettingsConfig) HasTailnetId() bool`

HasTailnetId returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *TailscaleNetworkFlowLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *TailscaleNetworkFlowLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *TailscaleNetworkFlowLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


