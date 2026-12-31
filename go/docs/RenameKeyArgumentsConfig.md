# RenameKeyArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to rename | [optional] 
**NewKey** | Pointer to **string** | The new key to rename to | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 

## Methods

### NewRenameKeyArgumentsConfig

`func NewRenameKeyArgumentsConfig() *RenameKeyArgumentsConfig`

NewRenameKeyArgumentsConfig instantiates a new RenameKeyArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRenameKeyArgumentsConfigWithDefaults

`func NewRenameKeyArgumentsConfigWithDefaults() *RenameKeyArgumentsConfig`

NewRenameKeyArgumentsConfigWithDefaults instantiates a new RenameKeyArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *RenameKeyArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *RenameKeyArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *RenameKeyArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *RenameKeyArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetNewKey

`func (o *RenameKeyArgumentsConfig) GetNewKey() string`

GetNewKey returns the NewKey field if non-nil, zero value otherwise.

### GetNewKeyOk

`func (o *RenameKeyArgumentsConfig) GetNewKeyOk() (*string, bool)`

GetNewKeyOk returns a tuple with the NewKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewKey

`func (o *RenameKeyArgumentsConfig) SetNewKey(v string)`

SetNewKey sets NewKey field to given value.

### HasNewKey

`func (o *RenameKeyArgumentsConfig) HasNewKey() bool`

HasNewKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *RenameKeyArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *RenameKeyArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *RenameKeyArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *RenameKeyArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


