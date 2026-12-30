# MlflowExperimentsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Auth** | [**MlflowExperimentsAuthConfig**](MlflowExperimentsAuthConfig.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (ISO 8601 / RFC 3339). | [optional] 
**BaseUrl** | **string** | Base URL of the MLflow tracking server. Must use HTTPS. Example: https://mlflow.example.com | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewMlflowExperimentsSettingsConfig

`func NewMlflowExperimentsSettingsConfig(auth MlflowExperimentsAuthConfig, baseUrl string, ) *MlflowExperimentsSettingsConfig`

NewMlflowExperimentsSettingsConfig instantiates a new MlflowExperimentsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMlflowExperimentsSettingsConfigWithDefaults

`func NewMlflowExperimentsSettingsConfigWithDefaults() *MlflowExperimentsSettingsConfig`

NewMlflowExperimentsSettingsConfigWithDefaults instantiates a new MlflowExperimentsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuth

`func (o *MlflowExperimentsSettingsConfig) GetAuth() MlflowExperimentsAuthConfig`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *MlflowExperimentsSettingsConfig) GetAuthOk() (*MlflowExperimentsAuthConfig, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *MlflowExperimentsSettingsConfig) SetAuth(v MlflowExperimentsAuthConfig)`

SetAuth sets Auth field to given value.


### GetBackfillStartTime

`func (o *MlflowExperimentsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *MlflowExperimentsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *MlflowExperimentsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *MlflowExperimentsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetBaseUrl

`func (o *MlflowExperimentsSettingsConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *MlflowExperimentsSettingsConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *MlflowExperimentsSettingsConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetRateLimit

`func (o *MlflowExperimentsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *MlflowExperimentsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *MlflowExperimentsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *MlflowExperimentsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *MlflowExperimentsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *MlflowExperimentsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *MlflowExperimentsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *MlflowExperimentsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


