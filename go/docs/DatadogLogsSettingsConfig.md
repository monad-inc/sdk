# DatadogLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ApplicationKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (RFC 3339). | [optional] 
**Indexes** | Pointer to **[]string** | Log indexes to search; empty searches all indexes. | [optional] 
**Query** | Pointer to **string** | Log search query; empty matches all logs. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Site** | **string** | Datadog site the organization is hosted on. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewDatadogLogsSettingsConfig

`func NewDatadogLogsSettingsConfig(apiKey ModelsSecret, applicationKey ModelsSecret, site string, ) *DatadogLogsSettingsConfig`

NewDatadogLogsSettingsConfig instantiates a new DatadogLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatadogLogsSettingsConfigWithDefaults

`func NewDatadogLogsSettingsConfigWithDefaults() *DatadogLogsSettingsConfig`

NewDatadogLogsSettingsConfigWithDefaults instantiates a new DatadogLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *DatadogLogsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *DatadogLogsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *DatadogLogsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetApplicationKey

`func (o *DatadogLogsSettingsConfig) GetApplicationKey() ModelsSecret`

GetApplicationKey returns the ApplicationKey field if non-nil, zero value otherwise.

### GetApplicationKeyOk

`func (o *DatadogLogsSettingsConfig) GetApplicationKeyOk() (*ModelsSecret, bool)`

GetApplicationKeyOk returns a tuple with the ApplicationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationKey

`func (o *DatadogLogsSettingsConfig) SetApplicationKey(v ModelsSecret)`

SetApplicationKey sets ApplicationKey field to given value.


### GetBackfillStartTime

`func (o *DatadogLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *DatadogLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *DatadogLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *DatadogLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetIndexes

`func (o *DatadogLogsSettingsConfig) GetIndexes() []string`

GetIndexes returns the Indexes field if non-nil, zero value otherwise.

### GetIndexesOk

`func (o *DatadogLogsSettingsConfig) GetIndexesOk() (*[]string, bool)`

GetIndexesOk returns a tuple with the Indexes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexes

`func (o *DatadogLogsSettingsConfig) SetIndexes(v []string)`

SetIndexes sets Indexes field to given value.

### HasIndexes

`func (o *DatadogLogsSettingsConfig) HasIndexes() bool`

HasIndexes returns a boolean if a field has been set.

### GetQuery

`func (o *DatadogLogsSettingsConfig) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *DatadogLogsSettingsConfig) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *DatadogLogsSettingsConfig) SetQuery(v string)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *DatadogLogsSettingsConfig) HasQuery() bool`

HasQuery returns a boolean if a field has been set.

### GetRateLimit

`func (o *DatadogLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *DatadogLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *DatadogLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *DatadogLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSite

`func (o *DatadogLogsSettingsConfig) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *DatadogLogsSettingsConfig) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *DatadogLogsSettingsConfig) SetSite(v string)`

SetSite sets Site field to given value.


### GetUseSyntheticData

`func (o *DatadogLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *DatadogLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *DatadogLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *DatadogLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


