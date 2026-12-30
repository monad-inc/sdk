# AikidoOauthIssuesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | **string** | Aikido API base URL. Defaults to https://app.aikido.dev. | 
**Cron** | Pointer to **string** | Cron expression for scheduling the input. | [optional] 
**FilterCodeRepoId** | Pointer to **string** | Filter issues to only those belonging to a given code repo. | [optional] 
**FilterContainerRepoId** | Pointer to **string** | Filter issues to only those belonging to a given container repo. | [optional] 
**FilterIssueType** | Pointer to **string** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. | [optional] 
**FilterLanguage** | Pointer to **string** | Filter issues by programming language, e.g. JS, GO, PY. | [optional] 
**FilterSeverity** | Pointer to **string** | Filter issues by severity. Allowed values: critical, high, medium, low. | [optional] 
**FilterStatus** | Pointer to **string** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewAikidoOauthIssuesSettingsConfig

`func NewAikidoOauthIssuesSettingsConfig(baseUrl string, ) *AikidoOauthIssuesSettingsConfig`

NewAikidoOauthIssuesSettingsConfig instantiates a new AikidoOauthIssuesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAikidoOauthIssuesSettingsConfigWithDefaults

`func NewAikidoOauthIssuesSettingsConfigWithDefaults() *AikidoOauthIssuesSettingsConfig`

NewAikidoOauthIssuesSettingsConfigWithDefaults instantiates a new AikidoOauthIssuesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseUrl

`func (o *AikidoOauthIssuesSettingsConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *AikidoOauthIssuesSettingsConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *AikidoOauthIssuesSettingsConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetCron

`func (o *AikidoOauthIssuesSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *AikidoOauthIssuesSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *AikidoOauthIssuesSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *AikidoOauthIssuesSettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetFilterCodeRepoId

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterCodeRepoId() string`

GetFilterCodeRepoId returns the FilterCodeRepoId field if non-nil, zero value otherwise.

### GetFilterCodeRepoIdOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterCodeRepoIdOk() (*string, bool)`

GetFilterCodeRepoIdOk returns a tuple with the FilterCodeRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterCodeRepoId

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterCodeRepoId(v string)`

SetFilterCodeRepoId sets FilterCodeRepoId field to given value.

### HasFilterCodeRepoId

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterCodeRepoId() bool`

HasFilterCodeRepoId returns a boolean if a field has been set.

### GetFilterContainerRepoId

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterContainerRepoId() string`

GetFilterContainerRepoId returns the FilterContainerRepoId field if non-nil, zero value otherwise.

### GetFilterContainerRepoIdOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterContainerRepoIdOk() (*string, bool)`

GetFilterContainerRepoIdOk returns a tuple with the FilterContainerRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterContainerRepoId

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterContainerRepoId(v string)`

SetFilterContainerRepoId sets FilterContainerRepoId field to given value.

### HasFilterContainerRepoId

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterContainerRepoId() bool`

HasFilterContainerRepoId returns a boolean if a field has been set.

### GetFilterIssueType

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterIssueType() string`

GetFilterIssueType returns the FilterIssueType field if non-nil, zero value otherwise.

### GetFilterIssueTypeOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterIssueTypeOk() (*string, bool)`

GetFilterIssueTypeOk returns a tuple with the FilterIssueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterIssueType

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterIssueType(v string)`

SetFilterIssueType sets FilterIssueType field to given value.

### HasFilterIssueType

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterIssueType() bool`

HasFilterIssueType returns a boolean if a field has been set.

### GetFilterLanguage

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterLanguage() string`

GetFilterLanguage returns the FilterLanguage field if non-nil, zero value otherwise.

### GetFilterLanguageOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterLanguageOk() (*string, bool)`

GetFilterLanguageOk returns a tuple with the FilterLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterLanguage

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterLanguage(v string)`

SetFilterLanguage sets FilterLanguage field to given value.

### HasFilterLanguage

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterLanguage() bool`

HasFilterLanguage returns a boolean if a field has been set.

### GetFilterSeverity

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterSeverity() string`

GetFilterSeverity returns the FilterSeverity field if non-nil, zero value otherwise.

### GetFilterSeverityOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterSeverityOk() (*string, bool)`

GetFilterSeverityOk returns a tuple with the FilterSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterSeverity

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterSeverity(v string)`

SetFilterSeverity sets FilterSeverity field to given value.

### HasFilterSeverity

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterSeverity() bool`

HasFilterSeverity returns a boolean if a field has been set.

### GetFilterStatus

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterStatus() string`

GetFilterStatus returns the FilterStatus field if non-nil, zero value otherwise.

### GetFilterStatusOk

`func (o *AikidoOauthIssuesSettingsConfig) GetFilterStatusOk() (*string, bool)`

GetFilterStatusOk returns a tuple with the FilterStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterStatus

`func (o *AikidoOauthIssuesSettingsConfig) SetFilterStatus(v string)`

SetFilterStatus sets FilterStatus field to given value.

### HasFilterStatus

`func (o *AikidoOauthIssuesSettingsConfig) HasFilterStatus() bool`

HasFilterStatus returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AikidoOauthIssuesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AikidoOauthIssuesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AikidoOauthIssuesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AikidoOauthIssuesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


