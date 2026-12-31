# DuplicateKeyValueToKeyArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to duplicate from the record | [optional] 
**NewKey** | Pointer to **string** | The new key to duplicate the value to | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 

## Methods

### NewDuplicateKeyValueToKeyArgumentsConfig

`func NewDuplicateKeyValueToKeyArgumentsConfig() *DuplicateKeyValueToKeyArgumentsConfig`

NewDuplicateKeyValueToKeyArgumentsConfig instantiates a new DuplicateKeyValueToKeyArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDuplicateKeyValueToKeyArgumentsConfigWithDefaults

`func NewDuplicateKeyValueToKeyArgumentsConfigWithDefaults() *DuplicateKeyValueToKeyArgumentsConfig`

NewDuplicateKeyValueToKeyArgumentsConfigWithDefaults instantiates a new DuplicateKeyValueToKeyArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetNewKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetNewKey() string`

GetNewKey returns the NewKey field if non-nil, zero value otherwise.

### GetNewKeyOk

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetNewKeyOk() (*string, bool)`

GetNewKeyOk returns a tuple with the NewKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) SetNewKey(v string)`

SetNewKey sets NewKey field to given value.

### HasNewKey

`func (o *DuplicateKeyValueToKeyArgumentsConfig) HasNewKey() bool`

HasNewKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *DuplicateKeyValueToKeyArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *DuplicateKeyValueToKeyArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *DuplicateKeyValueToKeyArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


