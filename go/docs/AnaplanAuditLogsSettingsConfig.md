# AnaplanAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Auth** | [**AnaplanAuthConfig**](AnaplanAuthConfig.md) |  | 
**AuthUrl** | Pointer to **string** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, no past records are fetched; subsequent syncs are incremental. | [optional] 
**EventType** | Pointer to **string** | Category of audit events to collect. Defaults to all. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewAnaplanAuditLogsSettingsConfig

`func NewAnaplanAuditLogsSettingsConfig(auth AnaplanAuthConfig, ) *AnaplanAuditLogsSettingsConfig`

NewAnaplanAuditLogsSettingsConfig instantiates a new AnaplanAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnaplanAuditLogsSettingsConfigWithDefaults

`func NewAnaplanAuditLogsSettingsConfigWithDefaults() *AnaplanAuditLogsSettingsConfig`

NewAnaplanAuditLogsSettingsConfigWithDefaults instantiates a new AnaplanAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuth

`func (o *AnaplanAuditLogsSettingsConfig) GetAuth() AnaplanAuthConfig`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *AnaplanAuditLogsSettingsConfig) GetAuthOk() (*AnaplanAuthConfig, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *AnaplanAuditLogsSettingsConfig) SetAuth(v AnaplanAuthConfig)`

SetAuth sets Auth field to given value.


### GetAuthUrl

`func (o *AnaplanAuditLogsSettingsConfig) GetAuthUrl() string`

GetAuthUrl returns the AuthUrl field if non-nil, zero value otherwise.

### GetAuthUrlOk

`func (o *AnaplanAuditLogsSettingsConfig) GetAuthUrlOk() (*string, bool)`

GetAuthUrlOk returns a tuple with the AuthUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthUrl

`func (o *AnaplanAuditLogsSettingsConfig) SetAuthUrl(v string)`

SetAuthUrl sets AuthUrl field to given value.

### HasAuthUrl

`func (o *AnaplanAuditLogsSettingsConfig) HasAuthUrl() bool`

HasAuthUrl returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *AnaplanAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *AnaplanAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *AnaplanAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *AnaplanAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetEventType

`func (o *AnaplanAuditLogsSettingsConfig) GetEventType() string`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *AnaplanAuditLogsSettingsConfig) GetEventTypeOk() (*string, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *AnaplanAuditLogsSettingsConfig) SetEventType(v string)`

SetEventType sets EventType field to given value.

### HasEventType

`func (o *AnaplanAuditLogsSettingsConfig) HasEventType() bool`

HasEventType returns a boolean if a field has been set.

### GetRateLimit

`func (o *AnaplanAuditLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *AnaplanAuditLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *AnaplanAuditLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *AnaplanAuditLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AnaplanAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AnaplanAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AnaplanAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AnaplanAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


