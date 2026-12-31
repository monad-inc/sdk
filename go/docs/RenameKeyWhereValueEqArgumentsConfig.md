# RenameKeyWhereValueEqArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to rename | [optional] 
**NewKey** | Pointer to **string** | The new key to rename to | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**Value** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewRenameKeyWhereValueEqArgumentsConfig

`func NewRenameKeyWhereValueEqArgumentsConfig() *RenameKeyWhereValueEqArgumentsConfig`

NewRenameKeyWhereValueEqArgumentsConfig instantiates a new RenameKeyWhereValueEqArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRenameKeyWhereValueEqArgumentsConfigWithDefaults

`func NewRenameKeyWhereValueEqArgumentsConfigWithDefaults() *RenameKeyWhereValueEqArgumentsConfig`

NewRenameKeyWhereValueEqArgumentsConfigWithDefaults instantiates a new RenameKeyWhereValueEqArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetNewKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetNewKey() string`

GetNewKey returns the NewKey field if non-nil, zero value otherwise.

### GetNewKeyOk

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetNewKeyOk() (*string, bool)`

GetNewKeyOk returns a tuple with the NewKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) SetNewKey(v string)`

SetNewKey sets NewKey field to given value.

### HasNewKey

`func (o *RenameKeyWhereValueEqArgumentsConfig) HasNewKey() bool`

HasNewKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *RenameKeyWhereValueEqArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *RenameKeyWhereValueEqArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.

### GetValue

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *RenameKeyWhereValueEqArgumentsConfig) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *RenameKeyWhereValueEqArgumentsConfig) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *RenameKeyWhereValueEqArgumentsConfig) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *RenameKeyWhereValueEqArgumentsConfig) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *RenameKeyWhereValueEqArgumentsConfig) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


