# AddIdArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to add to the record with id value | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**Type** | Pointer to **string** | The type of the identifier | [optional] 

## Methods

### NewAddIdArgumentsConfig

`func NewAddIdArgumentsConfig() *AddIdArgumentsConfig`

NewAddIdArgumentsConfig instantiates a new AddIdArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddIdArgumentsConfigWithDefaults

`func NewAddIdArgumentsConfigWithDefaults() *AddIdArgumentsConfig`

NewAddIdArgumentsConfigWithDefaults instantiates a new AddIdArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AddIdArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AddIdArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AddIdArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *AddIdArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *AddIdArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *AddIdArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *AddIdArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *AddIdArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.

### GetType

`func (o *AddIdArgumentsConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AddIdArgumentsConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AddIdArgumentsConfig) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AddIdArgumentsConfig) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


