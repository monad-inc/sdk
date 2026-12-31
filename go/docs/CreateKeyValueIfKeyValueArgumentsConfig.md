# CreateKeyValueIfKeyValueArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to add to the record | [optional] 
**KeyToWatch** | Pointer to **string** | The key to watch for | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**Value** | Pointer to **interface{}** |  | [optional] 
**ValueToWatch** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewCreateKeyValueIfKeyValueArgumentsConfig

`func NewCreateKeyValueIfKeyValueArgumentsConfig() *CreateKeyValueIfKeyValueArgumentsConfig`

NewCreateKeyValueIfKeyValueArgumentsConfig instantiates a new CreateKeyValueIfKeyValueArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateKeyValueIfKeyValueArgumentsConfigWithDefaults

`func NewCreateKeyValueIfKeyValueArgumentsConfigWithDefaults() *CreateKeyValueIfKeyValueArgumentsConfig`

NewCreateKeyValueIfKeyValueArgumentsConfigWithDefaults instantiates a new CreateKeyValueIfKeyValueArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetKeyToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetKeyToWatch() string`

GetKeyToWatch returns the KeyToWatch field if non-nil, zero value otherwise.

### GetKeyToWatchOk

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetKeyToWatchOk() (*string, bool)`

GetKeyToWatchOk returns a tuple with the KeyToWatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetKeyToWatch(v string)`

SetKeyToWatch sets KeyToWatch field to given value.

### HasKeyToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) HasKeyToWatch() bool`

HasKeyToWatch returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.

### GetValue

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *CreateKeyValueIfKeyValueArgumentsConfig) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetValueToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetValueToWatch() interface{}`

GetValueToWatch returns the ValueToWatch field if non-nil, zero value otherwise.

### GetValueToWatchOk

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) GetValueToWatchOk() (*interface{}, bool)`

GetValueToWatchOk returns a tuple with the ValueToWatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetValueToWatch(v interface{})`

SetValueToWatch sets ValueToWatch field to given value.

### HasValueToWatch

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) HasValueToWatch() bool`

HasValueToWatch returns a boolean if a field has been set.

### SetValueToWatchNil

`func (o *CreateKeyValueIfKeyValueArgumentsConfig) SetValueToWatchNil(b bool)`

 SetValueToWatchNil sets the value for ValueToWatch to be an explicit nil

### UnsetValueToWatch
`func (o *CreateKeyValueIfKeyValueArgumentsConfig) UnsetValueToWatch()`

UnsetValueToWatch ensures that no value is present for ValueToWatch, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


