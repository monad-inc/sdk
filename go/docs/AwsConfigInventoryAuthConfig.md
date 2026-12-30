# AwsConfigInventoryAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IamRole** | Pointer to [**AwsConfigInventoryIAMRoleVariant**](AwsConfigInventoryIAMRoleVariant.md) |  | [optional] 
**StaticCredentials** | Pointer to [**AwsConfigInventoryStaticCredentialsVariant**](AwsConfigInventoryStaticCredentialsVariant.md) |  | [optional] 
**Type** | **string** |  | 

## Methods

### NewAwsConfigInventoryAuthConfig

`func NewAwsConfigInventoryAuthConfig(type_ string, ) *AwsConfigInventoryAuthConfig`

NewAwsConfigInventoryAuthConfig instantiates a new AwsConfigInventoryAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAwsConfigInventoryAuthConfigWithDefaults

`func NewAwsConfigInventoryAuthConfigWithDefaults() *AwsConfigInventoryAuthConfig`

NewAwsConfigInventoryAuthConfigWithDefaults instantiates a new AwsConfigInventoryAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIamRole

`func (o *AwsConfigInventoryAuthConfig) GetIamRole() AwsConfigInventoryIAMRoleVariant`

GetIamRole returns the IamRole field if non-nil, zero value otherwise.

### GetIamRoleOk

`func (o *AwsConfigInventoryAuthConfig) GetIamRoleOk() (*AwsConfigInventoryIAMRoleVariant, bool)`

GetIamRoleOk returns a tuple with the IamRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIamRole

`func (o *AwsConfigInventoryAuthConfig) SetIamRole(v AwsConfigInventoryIAMRoleVariant)`

SetIamRole sets IamRole field to given value.

### HasIamRole

`func (o *AwsConfigInventoryAuthConfig) HasIamRole() bool`

HasIamRole returns a boolean if a field has been set.

### GetStaticCredentials

`func (o *AwsConfigInventoryAuthConfig) GetStaticCredentials() AwsConfigInventoryStaticCredentialsVariant`

GetStaticCredentials returns the StaticCredentials field if non-nil, zero value otherwise.

### GetStaticCredentialsOk

`func (o *AwsConfigInventoryAuthConfig) GetStaticCredentialsOk() (*AwsConfigInventoryStaticCredentialsVariant, bool)`

GetStaticCredentialsOk returns a tuple with the StaticCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStaticCredentials

`func (o *AwsConfigInventoryAuthConfig) SetStaticCredentials(v AwsConfigInventoryStaticCredentialsVariant)`

SetStaticCredentials sets StaticCredentials field to given value.

### HasStaticCredentials

`func (o *AwsConfigInventoryAuthConfig) HasStaticCredentials() bool`

HasStaticCredentials returns a boolean if a field has been set.

### GetType

`func (o *AwsConfigInventoryAuthConfig) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AwsConfigInventoryAuthConfig) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AwsConfigInventoryAuthConfig) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


