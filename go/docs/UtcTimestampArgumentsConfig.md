# UtcTimestampArgumentsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Format** | Pointer to [**UtcTimestampTimestampFormat**](UtcTimestampTimestampFormat.md) |  | [optional] 
**Key** | Pointer to **string** | The key to store the timestamp in | [optional] 
**OnTargetExists** | Pointer to [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 

## Methods

### NewUtcTimestampArgumentsConfig

`func NewUtcTimestampArgumentsConfig() *UtcTimestampArgumentsConfig`

NewUtcTimestampArgumentsConfig instantiates a new UtcTimestampArgumentsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUtcTimestampArgumentsConfigWithDefaults

`func NewUtcTimestampArgumentsConfigWithDefaults() *UtcTimestampArgumentsConfig`

NewUtcTimestampArgumentsConfigWithDefaults instantiates a new UtcTimestampArgumentsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFormat

`func (o *UtcTimestampArgumentsConfig) GetFormat() UtcTimestampTimestampFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *UtcTimestampArgumentsConfig) GetFormatOk() (*UtcTimestampTimestampFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *UtcTimestampArgumentsConfig) SetFormat(v UtcTimestampTimestampFormat)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *UtcTimestampArgumentsConfig) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetKey

`func (o *UtcTimestampArgumentsConfig) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *UtcTimestampArgumentsConfig) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *UtcTimestampArgumentsConfig) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *UtcTimestampArgumentsConfig) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetOnTargetExists

`func (o *UtcTimestampArgumentsConfig) GetOnTargetExists() OperationTargetExistsMode`

GetOnTargetExists returns the OnTargetExists field if non-nil, zero value otherwise.

### GetOnTargetExistsOk

`func (o *UtcTimestampArgumentsConfig) GetOnTargetExistsOk() (*OperationTargetExistsMode, bool)`

GetOnTargetExistsOk returns a tuple with the OnTargetExists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnTargetExists

`func (o *UtcTimestampArgumentsConfig) SetOnTargetExists(v OperationTargetExistsMode)`

SetOnTargetExists sets OnTargetExists field to given value.

### HasOnTargetExists

`func (o *UtcTimestampArgumentsConfig) HasOnTargetExists() bool`

HasOnTargetExists returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


