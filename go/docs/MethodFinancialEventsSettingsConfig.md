# MethodFinancialEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching events from on the first run; empty starts at the beginning of the current UTC day. | [optional] 
**Environment** | Pointer to **string** | Method environment to connect to: production, sandbox, or development. | [optional] 
**EventType** | Pointer to **string** | Only collect events of this type (e.g. credit_score.increased); empty collects every type. | [optional] 
**ResourceType** | Pointer to **string** | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. | [optional] 
**UseSyntheticData** | Pointer to **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Methods

### NewMethodFinancialEventsSettingsConfig

`func NewMethodFinancialEventsSettingsConfig(apiKey ModelsSecret, ) *MethodFinancialEventsSettingsConfig`

NewMethodFinancialEventsSettingsConfig instantiates a new MethodFinancialEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMethodFinancialEventsSettingsConfigWithDefaults

`func NewMethodFinancialEventsSettingsConfigWithDefaults() *MethodFinancialEventsSettingsConfig`

NewMethodFinancialEventsSettingsConfigWithDefaults instantiates a new MethodFinancialEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *MethodFinancialEventsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *MethodFinancialEventsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *MethodFinancialEventsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetBackfillStartTime

`func (o *MethodFinancialEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *MethodFinancialEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *MethodFinancialEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *MethodFinancialEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetEnvironment

`func (o *MethodFinancialEventsSettingsConfig) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *MethodFinancialEventsSettingsConfig) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *MethodFinancialEventsSettingsConfig) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *MethodFinancialEventsSettingsConfig) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetEventType

`func (o *MethodFinancialEventsSettingsConfig) GetEventType() string`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *MethodFinancialEventsSettingsConfig) GetEventTypeOk() (*string, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *MethodFinancialEventsSettingsConfig) SetEventType(v string)`

SetEventType sets EventType field to given value.

### HasEventType

`func (o *MethodFinancialEventsSettingsConfig) HasEventType() bool`

HasEventType returns a boolean if a field has been set.

### GetResourceType

`func (o *MethodFinancialEventsSettingsConfig) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *MethodFinancialEventsSettingsConfig) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *MethodFinancialEventsSettingsConfig) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.

### HasResourceType

`func (o *MethodFinancialEventsSettingsConfig) HasResourceType() bool`

HasResourceType returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *MethodFinancialEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *MethodFinancialEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *MethodFinancialEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *MethodFinancialEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


