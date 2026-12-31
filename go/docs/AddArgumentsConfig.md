# AddArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to add to the record | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**Value** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewAddArgumentsConfig

`func NewAddArgumentsConfig() *AddArgumentsConfig`

NewAddArgumentsConfig instantiates a new AddArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddArgumentsConfigWithDefaults

`func NewAddArgumentsConfigWithDefaults() *AddArgumentsConfig`

NewAddArgumentsConfigWithDefaults instantiates a new AddArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AddArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AddArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AddArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *AddArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *AddArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *AddArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *AddArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *AddArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.

### GetValue

`func (o *AddArgumentsConfig) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AddArgumentsConfig) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AddArgumentsConfig) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *AddArgumentsConfig) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *AddArgumentsConfig) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *AddArgumentsConfig) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


