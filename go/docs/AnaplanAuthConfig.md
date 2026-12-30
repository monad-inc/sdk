# AnaplanAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthType** | **string** |  | 
**Basic** | Pointer to [**AnaplanBasicAuthConfig**](AnaplanBasicAuthConfig.md) |  | [optional] 
**Certificate** | Pointer to [**AnaplanCertificateAuthConfig**](AnaplanCertificateAuthConfig.md) |  | [optional] 

## Methods

### NewAnaplanAuthConfig

`func NewAnaplanAuthConfig(authType string, ) *AnaplanAuthConfig`

NewAnaplanAuthConfig instantiates a new AnaplanAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnaplanAuthConfigWithDefaults

`func NewAnaplanAuthConfigWithDefaults() *AnaplanAuthConfig`

NewAnaplanAuthConfigWithDefaults instantiates a new AnaplanAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthType

`func (o *AnaplanAuthConfig) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *AnaplanAuthConfig) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *AnaplanAuthConfig) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetBasic

`func (o *AnaplanAuthConfig) GetBasic() AnaplanBasicAuthConfig`

GetBasic returns the Basic field if non-nil, zero value otherwise.

### GetBasicOk

`func (o *AnaplanAuthConfig) GetBasicOk() (*AnaplanBasicAuthConfig, bool)`

GetBasicOk returns a tuple with the Basic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasic

`func (o *AnaplanAuthConfig) SetBasic(v AnaplanBasicAuthConfig)`

SetBasic sets Basic field to given value.

### HasBasic

`func (o *AnaplanAuthConfig) HasBasic() bool`

HasBasic returns a boolean if a field has been set.

### GetCertificate

`func (o *AnaplanAuthConfig) GetCertificate() AnaplanCertificateAuthConfig`

GetCertificate returns the Certificate field if non-nil, zero value otherwise.

### GetCertificateOk

`func (o *AnaplanAuthConfig) GetCertificateOk() (*AnaplanCertificateAuthConfig, bool)`

GetCertificateOk returns a tuple with the Certificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificate

`func (o *AnaplanAuthConfig) SetCertificate(v AnaplanCertificateAuthConfig)`

SetCertificate sets Certificate field to given value.

### HasCertificate

`func (o *AnaplanAuthConfig) HasCertificate() bool`

HasCertificate returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


