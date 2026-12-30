# MlflowExperimentsAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthType** | **string** |  | 
**Basic** | Pointer to [**MlflowExperimentsAuthBasicVariant**](MlflowExperimentsAuthBasicVariant.md) |  | [optional] 
**Bearer** | Pointer to [**MlflowExperimentsAuthBearerVariant**](MlflowExperimentsAuthBearerVariant.md) |  | [optional] 
**None** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewMlflowExperimentsAuthConfig

`func NewMlflowExperimentsAuthConfig(authType string, ) *MlflowExperimentsAuthConfig`

NewMlflowExperimentsAuthConfig instantiates a new MlflowExperimentsAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMlflowExperimentsAuthConfigWithDefaults

`func NewMlflowExperimentsAuthConfigWithDefaults() *MlflowExperimentsAuthConfig`

NewMlflowExperimentsAuthConfigWithDefaults instantiates a new MlflowExperimentsAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthType

`func (o *MlflowExperimentsAuthConfig) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *MlflowExperimentsAuthConfig) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *MlflowExperimentsAuthConfig) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetBasic

`func (o *MlflowExperimentsAuthConfig) GetBasic() MlflowExperimentsAuthBasicVariant`

GetBasic returns the Basic field if non-nil, zero value otherwise.

### GetBasicOk

`func (o *MlflowExperimentsAuthConfig) GetBasicOk() (*MlflowExperimentsAuthBasicVariant, bool)`

GetBasicOk returns a tuple with the Basic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasic

`func (o *MlflowExperimentsAuthConfig) SetBasic(v MlflowExperimentsAuthBasicVariant)`

SetBasic sets Basic field to given value.

### HasBasic

`func (o *MlflowExperimentsAuthConfig) HasBasic() bool`

HasBasic returns a boolean if a field has been set.

### GetBearer

`func (o *MlflowExperimentsAuthConfig) GetBearer() MlflowExperimentsAuthBearerVariant`

GetBearer returns the Bearer field if non-nil, zero value otherwise.

### GetBearerOk

`func (o *MlflowExperimentsAuthConfig) GetBearerOk() (*MlflowExperimentsAuthBearerVariant, bool)`

GetBearerOk returns a tuple with the Bearer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBearer

`func (o *MlflowExperimentsAuthConfig) SetBearer(v MlflowExperimentsAuthBearerVariant)`

SetBearer sets Bearer field to given value.

### HasBearer

`func (o *MlflowExperimentsAuthConfig) HasBearer() bool`

HasBearer returns a boolean if a field has been set.

### GetNone

`func (o *MlflowExperimentsAuthConfig) GetNone() map[string]interface{}`

GetNone returns the None field if non-nil, zero value otherwise.

### GetNoneOk

`func (o *MlflowExperimentsAuthConfig) GetNoneOk() (*map[string]interface{}, bool)`

GetNoneOk returns a tuple with the None field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNone

`func (o *MlflowExperimentsAuthConfig) SetNone(v map[string]interface{})`

SetNone sets None field to given value.

### HasNone

`func (o *MlflowExperimentsAuthConfig) HasNone() bool`

HasNone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


