# RunzeroAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiToken** | Pointer to [**RunzeroAPITokenAuthConfig**](RunzeroAPITokenAuthConfig.md) |  | [optional] 
**AuthType** | **string** |  | 
**Oauth2** | Pointer to [**RunzeroOAuth2AuthConfig**](RunzeroOAuth2AuthConfig.md) |  | [optional] 

## Methods

### NewRunzeroAuthConfig

`func NewRunzeroAuthConfig(authType string, ) *RunzeroAuthConfig`

NewRunzeroAuthConfig instantiates a new RunzeroAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRunzeroAuthConfigWithDefaults

`func NewRunzeroAuthConfigWithDefaults() *RunzeroAuthConfig`

NewRunzeroAuthConfigWithDefaults instantiates a new RunzeroAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiToken

`func (o *RunzeroAuthConfig) GetApiToken() RunzeroAPITokenAuthConfig`

GetApiToken returns the ApiToken field if non-nil, zero value otherwise.

### GetApiTokenOk

`func (o *RunzeroAuthConfig) GetApiTokenOk() (*RunzeroAPITokenAuthConfig, bool)`

GetApiTokenOk returns a tuple with the ApiToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiToken

`func (o *RunzeroAuthConfig) SetApiToken(v RunzeroAPITokenAuthConfig)`

SetApiToken sets ApiToken field to given value.

### HasApiToken

`func (o *RunzeroAuthConfig) HasApiToken() bool`

HasApiToken returns a boolean if a field has been set.

### GetAuthType

`func (o *RunzeroAuthConfig) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *RunzeroAuthConfig) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *RunzeroAuthConfig) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetOauth2

`func (o *RunzeroAuthConfig) GetOauth2() RunzeroOAuth2AuthConfig`

GetOauth2 returns the Oauth2 field if non-nil, zero value otherwise.

### GetOauth2Ok

`func (o *RunzeroAuthConfig) GetOauth2Ok() (*RunzeroOAuth2AuthConfig, bool)`

GetOauth2Ok returns a tuple with the Oauth2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauth2

`func (o *RunzeroAuthConfig) SetOauth2(v RunzeroOAuth2AuthConfig)`

SetOauth2 sets Oauth2 field to given value.

### HasOauth2

`func (o *RunzeroAuthConfig) HasOauth2() bool`

HasOauth2 returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


