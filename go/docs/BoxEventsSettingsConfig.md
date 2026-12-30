# BoxEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventType** | Pointer to **[]string** | A list of event types to filter by. | [optional] 
**ImportHistoricalData** | Pointer to **bool** | On the first sync, also import up to 14 days of historical events (Box&#39;s streaming retention limit). Off by default, and existing pipelines running are not affected. For older data, use Box Reports: https://docs.box.com/en/box-admin-tools/reporting-and-insights/using-reports. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewBoxEventsSettingsConfig

`func NewBoxEventsSettingsConfig() *BoxEventsSettingsConfig`

NewBoxEventsSettingsConfig instantiates a new BoxEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBoxEventsSettingsConfigWithDefaults

`func NewBoxEventsSettingsConfigWithDefaults() *BoxEventsSettingsConfig`

NewBoxEventsSettingsConfigWithDefaults instantiates a new BoxEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEventType

`func (o *BoxEventsSettingsConfig) GetEventType() []string`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *BoxEventsSettingsConfig) GetEventTypeOk() (*[]string, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *BoxEventsSettingsConfig) SetEventType(v []string)`

SetEventType sets EventType field to given value.

### HasEventType

`func (o *BoxEventsSettingsConfig) HasEventType() bool`

HasEventType returns a boolean if a field has been set.

### GetImportHistoricalData

`func (o *BoxEventsSettingsConfig) GetImportHistoricalData() bool`

GetImportHistoricalData returns the ImportHistoricalData field if non-nil, zero value otherwise.

### GetImportHistoricalDataOk

`func (o *BoxEventsSettingsConfig) GetImportHistoricalDataOk() (*bool, bool)`

GetImportHistoricalDataOk returns a tuple with the ImportHistoricalData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImportHistoricalData

`func (o *BoxEventsSettingsConfig) SetImportHistoricalData(v bool)`

SetImportHistoricalData sets ImportHistoricalData field to given value.

### HasImportHistoricalData

`func (o *BoxEventsSettingsConfig) HasImportHistoricalData() bool`

HasImportHistoricalData returns a boolean if a field has been set.

### GetRateLimit

`func (o *BoxEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *BoxEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *BoxEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *BoxEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *BoxEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *BoxEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *BoxEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *BoxEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


