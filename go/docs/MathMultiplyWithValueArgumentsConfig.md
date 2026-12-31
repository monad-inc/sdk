# MathMultiplyWithValueArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The Key value to multiply | [optional] 
**NewKey** | Pointer to **string** | The key to store the result of the multiplication | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**Value** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewMathMultiplyWithValueArgumentsConfig

`func NewMathMultiplyWithValueArgumentsConfig() *MathMultiplyWithValueArgumentsConfig`

NewMathMultiplyWithValueArgumentsConfig instantiates a new MathMultiplyWithValueArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMathMultiplyWithValueArgumentsConfigWithDefaults

`func NewMathMultiplyWithValueArgumentsConfigWithDefaults() *MathMultiplyWithValueArgumentsConfig`

NewMathMultiplyWithValueArgumentsConfigWithDefaults instantiates a new MathMultiplyWithValueArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *MathMultiplyWithValueArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *MathMultiplyWithValueArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *MathMultiplyWithValueArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *MathMultiplyWithValueArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetNewKey

`func (o *MathMultiplyWithValueArgumentsConfig) GetNewKey() string`

GetNewKey returns the NewKey field if non-nil, zero value otherwise.

### GetNewKeyOk

`func (o *MathMultiplyWithValueArgumentsConfig) GetNewKeyOk() (*string, bool)`

GetNewKeyOk returns a tuple with the NewKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewKey

`func (o *MathMultiplyWithValueArgumentsConfig) SetNewKey(v string)`

SetNewKey sets NewKey field to given value.

### HasNewKey

`func (o *MathMultiplyWithValueArgumentsConfig) HasNewKey() bool`

HasNewKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *MathMultiplyWithValueArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *MathMultiplyWithValueArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *MathMultiplyWithValueArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *MathMultiplyWithValueArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.

### GetValue

`func (o *MathMultiplyWithValueArgumentsConfig) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *MathMultiplyWithValueArgumentsConfig) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *MathMultiplyWithValueArgumentsConfig) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *MathMultiplyWithValueArgumentsConfig) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *MathMultiplyWithValueArgumentsConfig) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *MathMultiplyWithValueArgumentsConfig) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


