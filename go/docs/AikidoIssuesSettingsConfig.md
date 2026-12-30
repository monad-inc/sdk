# AikidoIssuesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | Pointer to **string** | OAuth2 Client ID for API authentication. | [optional] 
**Cron** | Pointer to **string** | Cron expression for scheduling the input. | [optional] 
**FilterCodeRepoId** | Pointer to **string** | Filter issues to only those belonging to a given code repo. | [optional] 
**FilterContainerRepoId** | Pointer to **string** | Filter issues to only those belonging to a given container repo. | [optional] 
**FilterIssueType** | Pointer to **string** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. | [optional] 
**FilterLanguage** | Pointer to **string** | Filter issues by programming language, e.g. JS, GO, PY. | [optional] 
**FilterSeverity** | Pointer to **string** | Filter issues by severity. Allowed values: critical, high, medium, low. | [optional] 
**FilterStatus** | Pointer to **string** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewAikidoIssuesSettingsConfig

`func NewAikidoIssuesSettingsConfig() *AikidoIssuesSettingsConfig`

NewAikidoIssuesSettingsConfig instantiates a new AikidoIssuesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAikidoIssuesSettingsConfigWithDefaults

`func NewAikidoIssuesSettingsConfigWithDefaults() *AikidoIssuesSettingsConfig`

NewAikidoIssuesSettingsConfigWithDefaults instantiates a new AikidoIssuesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *AikidoIssuesSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *AikidoIssuesSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *AikidoIssuesSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *AikidoIssuesSettingsConfig) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetCron

`func (o *AikidoIssuesSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *AikidoIssuesSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *AikidoIssuesSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *AikidoIssuesSettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetFilterCodeRepoId

`func (o *AikidoIssuesSettingsConfig) GetFilterCodeRepoId() string`

GetFilterCodeRepoId returns the FilterCodeRepoId field if non-nil, zero value otherwise.

### GetFilterCodeRepoIdOk

`func (o *AikidoIssuesSettingsConfig) GetFilterCodeRepoIdOk() (*string, bool)`

GetFilterCodeRepoIdOk returns a tuple with the FilterCodeRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterCodeRepoId

`func (o *AikidoIssuesSettingsConfig) SetFilterCodeRepoId(v string)`

SetFilterCodeRepoId sets FilterCodeRepoId field to given value.

### HasFilterCodeRepoId

`func (o *AikidoIssuesSettingsConfig) HasFilterCodeRepoId() bool`

HasFilterCodeRepoId returns a boolean if a field has been set.

### GetFilterContainerRepoId

`func (o *AikidoIssuesSettingsConfig) GetFilterContainerRepoId() string`

GetFilterContainerRepoId returns the FilterContainerRepoId field if non-nil, zero value otherwise.

### GetFilterContainerRepoIdOk

`func (o *AikidoIssuesSettingsConfig) GetFilterContainerRepoIdOk() (*string, bool)`

GetFilterContainerRepoIdOk returns a tuple with the FilterContainerRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterContainerRepoId

`func (o *AikidoIssuesSettingsConfig) SetFilterContainerRepoId(v string)`

SetFilterContainerRepoId sets FilterContainerRepoId field to given value.

### HasFilterContainerRepoId

`func (o *AikidoIssuesSettingsConfig) HasFilterContainerRepoId() bool`

HasFilterContainerRepoId returns a boolean if a field has been set.

### GetFilterIssueType

`func (o *AikidoIssuesSettingsConfig) GetFilterIssueType() string`

GetFilterIssueType returns the FilterIssueType field if non-nil, zero value otherwise.

### GetFilterIssueTypeOk

`func (o *AikidoIssuesSettingsConfig) GetFilterIssueTypeOk() (*string, bool)`

GetFilterIssueTypeOk returns a tuple with the FilterIssueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterIssueType

`func (o *AikidoIssuesSettingsConfig) SetFilterIssueType(v string)`

SetFilterIssueType sets FilterIssueType field to given value.

### HasFilterIssueType

`func (o *AikidoIssuesSettingsConfig) HasFilterIssueType() bool`

HasFilterIssueType returns a boolean if a field has been set.

### GetFilterLanguage

`func (o *AikidoIssuesSettingsConfig) GetFilterLanguage() string`

GetFilterLanguage returns the FilterLanguage field if non-nil, zero value otherwise.

### GetFilterLanguageOk

`func (o *AikidoIssuesSettingsConfig) GetFilterLanguageOk() (*string, bool)`

GetFilterLanguageOk returns a tuple with the FilterLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterLanguage

`func (o *AikidoIssuesSettingsConfig) SetFilterLanguage(v string)`

SetFilterLanguage sets FilterLanguage field to given value.

### HasFilterLanguage

`func (o *AikidoIssuesSettingsConfig) HasFilterLanguage() bool`

HasFilterLanguage returns a boolean if a field has been set.

### GetFilterSeverity

`func (o *AikidoIssuesSettingsConfig) GetFilterSeverity() string`

GetFilterSeverity returns the FilterSeverity field if non-nil, zero value otherwise.

### GetFilterSeverityOk

`func (o *AikidoIssuesSettingsConfig) GetFilterSeverityOk() (*string, bool)`

GetFilterSeverityOk returns a tuple with the FilterSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterSeverity

`func (o *AikidoIssuesSettingsConfig) SetFilterSeverity(v string)`

SetFilterSeverity sets FilterSeverity field to given value.

### HasFilterSeverity

`func (o *AikidoIssuesSettingsConfig) HasFilterSeverity() bool`

HasFilterSeverity returns a boolean if a field has been set.

### GetFilterStatus

`func (o *AikidoIssuesSettingsConfig) GetFilterStatus() string`

GetFilterStatus returns the FilterStatus field if non-nil, zero value otherwise.

### GetFilterStatusOk

`func (o *AikidoIssuesSettingsConfig) GetFilterStatusOk() (*string, bool)`

GetFilterStatusOk returns a tuple with the FilterStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterStatus

`func (o *AikidoIssuesSettingsConfig) SetFilterStatus(v string)`

SetFilterStatus sets FilterStatus field to given value.

### HasFilterStatus

`func (o *AikidoIssuesSettingsConfig) HasFilterStatus() bool`

HasFilterStatus returns a boolean if a field has been set.

### GetRateLimit

`func (o *AikidoIssuesSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *AikidoIssuesSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *AikidoIssuesSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *AikidoIssuesSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AikidoIssuesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AikidoIssuesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AikidoIssuesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AikidoIssuesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


