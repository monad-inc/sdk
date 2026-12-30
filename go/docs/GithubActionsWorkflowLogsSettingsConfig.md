# GithubActionsWorkflowLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**GithubActionsWorkflowLogsAuthConfig**](GithubActionsWorkflowLogsAuthConfig.md) |  | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching log data from (RFC3339). Defaults to the current time on first sync. Captures runs whose updated_at is after this time, subject to MaxJobExecutionHours — runs whose duration exceeds that configured cap may be missed near the backfill boundary. Values older than 30 days are silently clipped to a 30-day lookback cap (a safety bound, tighter than GitHub&#39;s ~90-day log retention). | [optional] 
**MaxJobExecutionHours** | Pointer to **int32** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. | [optional] 
**Owner** | **string** | The owner of the repository (user or organization). | 
**Repo** | **string** | The name of the repository. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewGithubActionsWorkflowLogsSettingsConfig

`func NewGithubActionsWorkflowLogsSettingsConfig(owner string, repo string, ) *GithubActionsWorkflowLogsSettingsConfig`

NewGithubActionsWorkflowLogsSettingsConfig instantiates a new GithubActionsWorkflowLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGithubActionsWorkflowLogsSettingsConfigWithDefaults

`func NewGithubActionsWorkflowLogsSettingsConfigWithDefaults() *GithubActionsWorkflowLogsSettingsConfig`

NewGithubActionsWorkflowLogsSettingsConfigWithDefaults instantiates a new GithubActionsWorkflowLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetAuthConfig() GithubActionsWorkflowLogsAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetAuthConfigOk() (*GithubActionsWorkflowLogsAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetAuthConfig(v GithubActionsWorkflowLogsAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *GithubActionsWorkflowLogsSettingsConfig) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *GithubActionsWorkflowLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetMaxJobExecutionHours

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetMaxJobExecutionHours() int32`

GetMaxJobExecutionHours returns the MaxJobExecutionHours field if non-nil, zero value otherwise.

### GetMaxJobExecutionHoursOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetMaxJobExecutionHoursOk() (*int32, bool)`

GetMaxJobExecutionHoursOk returns a tuple with the MaxJobExecutionHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxJobExecutionHours

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetMaxJobExecutionHours(v int32)`

SetMaxJobExecutionHours sets MaxJobExecutionHours field to given value.

### HasMaxJobExecutionHours

`func (o *GithubActionsWorkflowLogsSettingsConfig) HasMaxJobExecutionHours() bool`

HasMaxJobExecutionHours returns a boolean if a field has been set.

### GetOwner

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetRepo

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetRepo() string`

GetRepo returns the Repo field if non-nil, zero value otherwise.

### GetRepoOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetRepoOk() (*string, bool)`

GetRepoOk returns a tuple with the Repo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepo

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetRepo(v string)`

SetRepo sets Repo field to given value.


### GetUseSyntheticData

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *GithubActionsWorkflowLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *GithubActionsWorkflowLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *GithubActionsWorkflowLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


