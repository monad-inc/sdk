# DtmAlertsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlertTypes** | Pointer to **[]string** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. | [optional] 
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. | [optional] 
**IncludeDocuments** | Pointer to **bool** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. | [optional] 
**MscoreGte** | Pointer to **int32** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Severities** | Pointer to **[]string** | Severities optionally restricts collection to specific severities. Empty collects every severity. | [optional] 
**Statuses** | Pointer to **[]string** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. | [optional] 
**Truncate** | Pointer to **int32** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData generates demo data instead of hitting the real GTI API. | [optional] 

## Methods

### NewDtmAlertsSettingsConfig

`func NewDtmAlertsSettingsConfig(apiKey ModelsSecret, ) *DtmAlertsSettingsConfig`

NewDtmAlertsSettingsConfig instantiates a new DtmAlertsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDtmAlertsSettingsConfigWithDefaults

`func NewDtmAlertsSettingsConfigWithDefaults() *DtmAlertsSettingsConfig`

NewDtmAlertsSettingsConfigWithDefaults instantiates a new DtmAlertsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlertTypes

`func (o *DtmAlertsSettingsConfig) GetAlertTypes() []string`

GetAlertTypes returns the AlertTypes field if non-nil, zero value otherwise.

### GetAlertTypesOk

`func (o *DtmAlertsSettingsConfig) GetAlertTypesOk() (*[]string, bool)`

GetAlertTypesOk returns a tuple with the AlertTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertTypes

`func (o *DtmAlertsSettingsConfig) SetAlertTypes(v []string)`

SetAlertTypes sets AlertTypes field to given value.

### HasAlertTypes

`func (o *DtmAlertsSettingsConfig) HasAlertTypes() bool`

HasAlertTypes returns a boolean if a field has been set.

### GetApiKey

`func (o *DtmAlertsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *DtmAlertsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *DtmAlertsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetBackfillStartTime

`func (o *DtmAlertsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *DtmAlertsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *DtmAlertsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *DtmAlertsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetIncludeDocuments

`func (o *DtmAlertsSettingsConfig) GetIncludeDocuments() bool`

GetIncludeDocuments returns the IncludeDocuments field if non-nil, zero value otherwise.

### GetIncludeDocumentsOk

`func (o *DtmAlertsSettingsConfig) GetIncludeDocumentsOk() (*bool, bool)`

GetIncludeDocumentsOk returns a tuple with the IncludeDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeDocuments

`func (o *DtmAlertsSettingsConfig) SetIncludeDocuments(v bool)`

SetIncludeDocuments sets IncludeDocuments field to given value.

### HasIncludeDocuments

`func (o *DtmAlertsSettingsConfig) HasIncludeDocuments() bool`

HasIncludeDocuments returns a boolean if a field has been set.

### GetMscoreGte

`func (o *DtmAlertsSettingsConfig) GetMscoreGte() int32`

GetMscoreGte returns the MscoreGte field if non-nil, zero value otherwise.

### GetMscoreGteOk

`func (o *DtmAlertsSettingsConfig) GetMscoreGteOk() (*int32, bool)`

GetMscoreGteOk returns a tuple with the MscoreGte field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMscoreGte

`func (o *DtmAlertsSettingsConfig) SetMscoreGte(v int32)`

SetMscoreGte sets MscoreGte field to given value.

### HasMscoreGte

`func (o *DtmAlertsSettingsConfig) HasMscoreGte() bool`

HasMscoreGte returns a boolean if a field has been set.

### GetRateLimit

`func (o *DtmAlertsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *DtmAlertsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *DtmAlertsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *DtmAlertsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSeverities

`func (o *DtmAlertsSettingsConfig) GetSeverities() []string`

GetSeverities returns the Severities field if non-nil, zero value otherwise.

### GetSeveritiesOk

`func (o *DtmAlertsSettingsConfig) GetSeveritiesOk() (*[]string, bool)`

GetSeveritiesOk returns a tuple with the Severities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverities

`func (o *DtmAlertsSettingsConfig) SetSeverities(v []string)`

SetSeverities sets Severities field to given value.

### HasSeverities

`func (o *DtmAlertsSettingsConfig) HasSeverities() bool`

HasSeverities returns a boolean if a field has been set.

### GetStatuses

`func (o *DtmAlertsSettingsConfig) GetStatuses() []string`

GetStatuses returns the Statuses field if non-nil, zero value otherwise.

### GetStatusesOk

`func (o *DtmAlertsSettingsConfig) GetStatusesOk() (*[]string, bool)`

GetStatusesOk returns a tuple with the Statuses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatuses

`func (o *DtmAlertsSettingsConfig) SetStatuses(v []string)`

SetStatuses sets Statuses field to given value.

### HasStatuses

`func (o *DtmAlertsSettingsConfig) HasStatuses() bool`

HasStatuses returns a boolean if a field has been set.

### GetTruncate

`func (o *DtmAlertsSettingsConfig) GetTruncate() int32`

GetTruncate returns the Truncate field if non-nil, zero value otherwise.

### GetTruncateOk

`func (o *DtmAlertsSettingsConfig) GetTruncateOk() (*int32, bool)`

GetTruncateOk returns a tuple with the Truncate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncate

`func (o *DtmAlertsSettingsConfig) SetTruncate(v int32)`

SetTruncate sets Truncate field to given value.

### HasTruncate

`func (o *DtmAlertsSettingsConfig) HasTruncate() bool`

HasTruncate returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *DtmAlertsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *DtmAlertsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *DtmAlertsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *DtmAlertsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


