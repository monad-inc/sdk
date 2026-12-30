# AikidoOauthActivityLogSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActionFilter** | Pointer to **string** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**BaseUrl** | **string** | Aikido API base URL. Defaults to https://app.aikido.dev. | 
**CloudId** | Pointer to **string** | CloudID is an optional Aikido cloud integration ID to scope results. | [optional] 
**RepositoryId** | Pointer to **string** | RepositoryID is an optional Aikido repository ID to scope results. | [optional] 
**Search** | Pointer to **string** | Free-text search term to filter activity log entries. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserTypeFilter** | Pointer to **string** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. | [optional] 

## Methods

### NewAikidoOauthActivityLogSettingsConfig

`func NewAikidoOauthActivityLogSettingsConfig(baseUrl string, ) *AikidoOauthActivityLogSettingsConfig`

NewAikidoOauthActivityLogSettingsConfig instantiates a new AikidoOauthActivityLogSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAikidoOauthActivityLogSettingsConfigWithDefaults

`func NewAikidoOauthActivityLogSettingsConfigWithDefaults() *AikidoOauthActivityLogSettingsConfig`

NewAikidoOauthActivityLogSettingsConfigWithDefaults instantiates a new AikidoOauthActivityLogSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActionFilter

`func (o *AikidoOauthActivityLogSettingsConfig) GetActionFilter() string`

GetActionFilter returns the ActionFilter field if non-nil, zero value otherwise.

### GetActionFilterOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetActionFilterOk() (*string, bool)`

GetActionFilterOk returns a tuple with the ActionFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionFilter

`func (o *AikidoOauthActivityLogSettingsConfig) SetActionFilter(v string)`

SetActionFilter sets ActionFilter field to given value.

### HasActionFilter

`func (o *AikidoOauthActivityLogSettingsConfig) HasActionFilter() bool`

HasActionFilter returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *AikidoOauthActivityLogSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *AikidoOauthActivityLogSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *AikidoOauthActivityLogSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetBaseUrl

`func (o *AikidoOauthActivityLogSettingsConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *AikidoOauthActivityLogSettingsConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetCloudId

`func (o *AikidoOauthActivityLogSettingsConfig) GetCloudId() string`

GetCloudId returns the CloudId field if non-nil, zero value otherwise.

### GetCloudIdOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetCloudIdOk() (*string, bool)`

GetCloudIdOk returns a tuple with the CloudId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudId

`func (o *AikidoOauthActivityLogSettingsConfig) SetCloudId(v string)`

SetCloudId sets CloudId field to given value.

### HasCloudId

`func (o *AikidoOauthActivityLogSettingsConfig) HasCloudId() bool`

HasCloudId returns a boolean if a field has been set.

### GetRepositoryId

`func (o *AikidoOauthActivityLogSettingsConfig) GetRepositoryId() string`

GetRepositoryId returns the RepositoryId field if non-nil, zero value otherwise.

### GetRepositoryIdOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetRepositoryIdOk() (*string, bool)`

GetRepositoryIdOk returns a tuple with the RepositoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryId

`func (o *AikidoOauthActivityLogSettingsConfig) SetRepositoryId(v string)`

SetRepositoryId sets RepositoryId field to given value.

### HasRepositoryId

`func (o *AikidoOauthActivityLogSettingsConfig) HasRepositoryId() bool`

HasRepositoryId returns a boolean if a field has been set.

### GetSearch

`func (o *AikidoOauthActivityLogSettingsConfig) GetSearch() string`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetSearchOk() (*string, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *AikidoOauthActivityLogSettingsConfig) SetSearch(v string)`

SetSearch sets Search field to given value.

### HasSearch

`func (o *AikidoOauthActivityLogSettingsConfig) HasSearch() bool`

HasSearch returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AikidoOauthActivityLogSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AikidoOauthActivityLogSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AikidoOauthActivityLogSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserTypeFilter

`func (o *AikidoOauthActivityLogSettingsConfig) GetUserTypeFilter() string`

GetUserTypeFilter returns the UserTypeFilter field if non-nil, zero value otherwise.

### GetUserTypeFilterOk

`func (o *AikidoOauthActivityLogSettingsConfig) GetUserTypeFilterOk() (*string, bool)`

GetUserTypeFilterOk returns a tuple with the UserTypeFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserTypeFilter

`func (o *AikidoOauthActivityLogSettingsConfig) SetUserTypeFilter(v string)`

SetUserTypeFilter sets UserTypeFilter field to given value.

### HasUserTypeFilter

`func (o *AikidoOauthActivityLogSettingsConfig) HasUserTypeFilter() bool`

HasUserTypeFilter returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


