# AikidoActivityLogSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActionFilter** | Pointer to **string** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**ClientId** | Pointer to **string** | OAuth2 Client ID for API authentication. | [optional] 
**CloudId** | Pointer to **string** | CloudID is an optional Aikido cloud integration ID to scope results. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**RepositoryId** | Pointer to **string** | RepositoryID is an optional Aikido repository ID to scope results. | [optional] 
**Search** | Pointer to **string** | Free-text search term to filter activity log entries. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserTypeFilter** | Pointer to **string** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. | [optional] 

## Methods

### NewAikidoActivityLogSettingsConfig

`func NewAikidoActivityLogSettingsConfig() *AikidoActivityLogSettingsConfig`

NewAikidoActivityLogSettingsConfig instantiates a new AikidoActivityLogSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAikidoActivityLogSettingsConfigWithDefaults

`func NewAikidoActivityLogSettingsConfigWithDefaults() *AikidoActivityLogSettingsConfig`

NewAikidoActivityLogSettingsConfigWithDefaults instantiates a new AikidoActivityLogSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActionFilter

`func (o *AikidoActivityLogSettingsConfig) GetActionFilter() string`

GetActionFilter returns the ActionFilter field if non-nil, zero value otherwise.

### GetActionFilterOk

`func (o *AikidoActivityLogSettingsConfig) GetActionFilterOk() (*string, bool)`

GetActionFilterOk returns a tuple with the ActionFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionFilter

`func (o *AikidoActivityLogSettingsConfig) SetActionFilter(v string)`

SetActionFilter sets ActionFilter field to given value.

### HasActionFilter

`func (o *AikidoActivityLogSettingsConfig) HasActionFilter() bool`

HasActionFilter returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *AikidoActivityLogSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *AikidoActivityLogSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *AikidoActivityLogSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *AikidoActivityLogSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *AikidoActivityLogSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *AikidoActivityLogSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *AikidoActivityLogSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *AikidoActivityLogSettingsConfig) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetCloudId

`func (o *AikidoActivityLogSettingsConfig) GetCloudId() string`

GetCloudId returns the CloudId field if non-nil, zero value otherwise.

### GetCloudIdOk

`func (o *AikidoActivityLogSettingsConfig) GetCloudIdOk() (*string, bool)`

GetCloudIdOk returns a tuple with the CloudId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudId

`func (o *AikidoActivityLogSettingsConfig) SetCloudId(v string)`

SetCloudId sets CloudId field to given value.

### HasCloudId

`func (o *AikidoActivityLogSettingsConfig) HasCloudId() bool`

HasCloudId returns a boolean if a field has been set.

### GetRateLimit

`func (o *AikidoActivityLogSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *AikidoActivityLogSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *AikidoActivityLogSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *AikidoActivityLogSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetRepositoryId

`func (o *AikidoActivityLogSettingsConfig) GetRepositoryId() string`

GetRepositoryId returns the RepositoryId field if non-nil, zero value otherwise.

### GetRepositoryIdOk

`func (o *AikidoActivityLogSettingsConfig) GetRepositoryIdOk() (*string, bool)`

GetRepositoryIdOk returns a tuple with the RepositoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryId

`func (o *AikidoActivityLogSettingsConfig) SetRepositoryId(v string)`

SetRepositoryId sets RepositoryId field to given value.

### HasRepositoryId

`func (o *AikidoActivityLogSettingsConfig) HasRepositoryId() bool`

HasRepositoryId returns a boolean if a field has been set.

### GetSearch

`func (o *AikidoActivityLogSettingsConfig) GetSearch() string`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *AikidoActivityLogSettingsConfig) GetSearchOk() (*string, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *AikidoActivityLogSettingsConfig) SetSearch(v string)`

SetSearch sets Search field to given value.

### HasSearch

`func (o *AikidoActivityLogSettingsConfig) HasSearch() bool`

HasSearch returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AikidoActivityLogSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AikidoActivityLogSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AikidoActivityLogSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AikidoActivityLogSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserTypeFilter

`func (o *AikidoActivityLogSettingsConfig) GetUserTypeFilter() string`

GetUserTypeFilter returns the UserTypeFilter field if non-nil, zero value otherwise.

### GetUserTypeFilterOk

`func (o *AikidoActivityLogSettingsConfig) GetUserTypeFilterOk() (*string, bool)`

GetUserTypeFilterOk returns a tuple with the UserTypeFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserTypeFilter

`func (o *AikidoActivityLogSettingsConfig) SetUserTypeFilter(v string)`

SetUserTypeFilter sets UserTypeFilter field to given value.

### HasUserTypeFilter

`func (o *AikidoActivityLogSettingsConfig) HasUserTypeFilter() bool`

HasUserTypeFilter returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


