# MutateTypeArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **string** | The key to mutate the type of | [optional] 
**OnParseError** | Pointer to [**MutateTypeParseErrorMode**](MutateTypeParseErrorMode.md) |  | [optional] 
**Type** | Pointer to **string** | The new type of the key | [optional] 

## Methods

### NewMutateTypeArgumentsConfig

`func NewMutateTypeArgumentsConfig() *MutateTypeArgumentsConfig`

NewMutateTypeArgumentsConfig instantiates a new MutateTypeArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMutateTypeArgumentsConfigWithDefaults

`func NewMutateTypeArgumentsConfigWithDefaults() *MutateTypeArgumentsConfig`

NewMutateTypeArgumentsConfigWithDefaults instantiates a new MutateTypeArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *MutateTypeArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *MutateTypeArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *MutateTypeArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *MutateTypeArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetOnParseError

`func (o *MutateTypeArgumentsConfig) GetOnParseError() MutateTypeParseErrorMode`

GetOnParseError returns the OnParseError field if non-nil, zero value otherwise.

### GetOnParseErrorOk

`func (o *MutateTypeArgumentsConfig) GetOnParseErrorOk() (*MutateTypeParseErrorMode, bool)`

GetOnParseErrorOk returns a tuple with the OnParseError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnParseError

`func (o *MutateTypeArgumentsConfig) SetOnParseError(v MutateTypeParseErrorMode)`

SetOnParseError sets OnParseError field to given value.

### HasOnParseError

`func (o *MutateTypeArgumentsConfig) HasOnParseError() bool`

HasOnParseError returns a boolean if a field has been set.

### GetType

`func (o *MutateTypeArgumentsConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MutateTypeArgumentsConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MutateTypeArgumentsConfig) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MutateTypeArgumentsConfig) HasType() bool`

HasType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


