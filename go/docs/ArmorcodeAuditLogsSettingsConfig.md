# ArmorcodeAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**AuditLogLevel** | [**ArmorcodeAuditLogsAuditLogLevel**](ArmorcodeAuditLogsAuditLogLevel.md) |  | 
**BackfillStartTime** | Pointer to **string** |  | [optional] 
**BaseUrl** | Pointer to **string** | Base URL of the ArmorCode instance: app (US, default), eu, or &lt;customername&gt;.armorcode.com for a private instance. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewArmorcodeAuditLogsSettingsConfig

`func NewArmorcodeAuditLogsSettingsConfig(apiKey ModelsSecret, auditLogLevel ArmorcodeAuditLogsAuditLogLevel, ) *ArmorcodeAuditLogsSettingsConfig`

NewArmorcodeAuditLogsSettingsConfig instantiates a new ArmorcodeAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewArmorcodeAuditLogsSettingsConfigWithDefaults

`func NewArmorcodeAuditLogsSettingsConfigWithDefaults() *ArmorcodeAuditLogsSettingsConfig`

NewArmorcodeAuditLogsSettingsConfigWithDefaults instantiates a new ArmorcodeAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *ArmorcodeAuditLogsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *ArmorcodeAuditLogsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetAuditLogLevel

`func (o *ArmorcodeAuditLogsSettingsConfig) GetAuditLogLevel() ArmorcodeAuditLogsAuditLogLevel`

GetAuditLogLevel returns the AuditLogLevel field if non-nil, zero value otherwise.

### GetAuditLogLevelOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetAuditLogLevelOk() (*ArmorcodeAuditLogsAuditLogLevel, bool)`

GetAuditLogLevelOk returns a tuple with the AuditLogLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditLogLevel

`func (o *ArmorcodeAuditLogsSettingsConfig) SetAuditLogLevel(v ArmorcodeAuditLogsAuditLogLevel)`

SetAuditLogLevel sets AuditLogLevel field to given value.


### GetBackfillStartTime

`func (o *ArmorcodeAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *ArmorcodeAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *ArmorcodeAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetBaseUrl

`func (o *ArmorcodeAuditLogsSettingsConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *ArmorcodeAuditLogsSettingsConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.

### HasBaseUrl

`func (o *ArmorcodeAuditLogsSettingsConfig) HasBaseUrl() bool`

HasBaseUrl returns a boolean if a field has been set.

### GetRateLimit

`func (o *ArmorcodeAuditLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *ArmorcodeAuditLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *ArmorcodeAuditLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *ArmorcodeAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ArmorcodeAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ArmorcodeAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ArmorcodeAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


