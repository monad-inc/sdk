# BuildkiteAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date (RFC3339) to start fetching data from. If not specified, syncing starts from the current time and no past records are backfilled. All syncs thereafter are incremental. | [optional] 
**OrgSlug** | **string** | The URL slug of your Buildkite organizations | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 

## Methods

### NewBuildkiteAuditLogsSettingsConfig

`func NewBuildkiteAuditLogsSettingsConfig(orgSlug string, ) *BuildkiteAuditLogsSettingsConfig`

NewBuildkiteAuditLogsSettingsConfig instantiates a new BuildkiteAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildkiteAuditLogsSettingsConfigWithDefaults

`func NewBuildkiteAuditLogsSettingsConfigWithDefaults() *BuildkiteAuditLogsSettingsConfig`

NewBuildkiteAuditLogsSettingsConfigWithDefaults instantiates a new BuildkiteAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *BuildkiteAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *BuildkiteAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *BuildkiteAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *BuildkiteAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetOrgSlug

`func (o *BuildkiteAuditLogsSettingsConfig) GetOrgSlug() string`

GetOrgSlug returns the OrgSlug field if non-nil, zero value otherwise.

### GetOrgSlugOk

`func (o *BuildkiteAuditLogsSettingsConfig) GetOrgSlugOk() (*string, bool)`

GetOrgSlugOk returns a tuple with the OrgSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgSlug

`func (o *BuildkiteAuditLogsSettingsConfig) SetOrgSlug(v string)`

SetOrgSlug sets OrgSlug field to given value.


### GetRateLimit

`func (o *BuildkiteAuditLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *BuildkiteAuditLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *BuildkiteAuditLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *BuildkiteAuditLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


