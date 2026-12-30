# TailscaleAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Backfill start time in RFC3339 format (optional). If not provided, starts from 90 days ago (API limit). | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**TailnetId** | **string** | Your Tailnet ID. Find it in the Tailscale admin console under Settings &gt; General. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewTailscaleAuditLogsSettingsConfig

`func NewTailscaleAuditLogsSettingsConfig(tailnetId string, ) *TailscaleAuditLogsSettingsConfig`

NewTailscaleAuditLogsSettingsConfig instantiates a new TailscaleAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTailscaleAuditLogsSettingsConfigWithDefaults

`func NewTailscaleAuditLogsSettingsConfigWithDefaults() *TailscaleAuditLogsSettingsConfig`

NewTailscaleAuditLogsSettingsConfigWithDefaults instantiates a new TailscaleAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *TailscaleAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *TailscaleAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *TailscaleAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *TailscaleAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRateLimit

`func (o *TailscaleAuditLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *TailscaleAuditLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *TailscaleAuditLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *TailscaleAuditLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetTailnetId

`func (o *TailscaleAuditLogsSettingsConfig) GetTailnetId() string`

GetTailnetId returns the TailnetId field if non-nil, zero value otherwise.

### GetTailnetIdOk

`func (o *TailscaleAuditLogsSettingsConfig) GetTailnetIdOk() (*string, bool)`

GetTailnetIdOk returns a tuple with the TailnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTailnetId

`func (o *TailscaleAuditLogsSettingsConfig) SetTailnetId(v string)`

SetTailnetId sets TailnetId field to given value.


### GetUseSyntheticData

`func (o *TailscaleAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *TailscaleAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *TailscaleAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *TailscaleAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


