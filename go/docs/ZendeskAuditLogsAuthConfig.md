# ZendeskAuditLogsAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiAuth** | Pointer to [**ZendeskAuditLogsAPIAuthConfig**](ZendeskAuditLogsAPIAuthConfig.md) |  | [optional] 
**AuthType** | [**ZendeskAuditLogsAuthType**](ZendeskAuditLogsAuthType.md) |  | 
**ClientCredentials** | Pointer to [**ZendeskAuditLogsClientCredentialsAuthConfig**](ZendeskAuditLogsClientCredentialsAuthConfig.md) |  | [optional] 
**Oauth** | Pointer to [**ZendeskAuditLogsOAuthConfig**](ZendeskAuditLogsOAuthConfig.md) |  | [optional] 

## Methods

### NewZendeskAuditLogsAuthConfig

`func NewZendeskAuditLogsAuthConfig(authType ZendeskAuditLogsAuthType, ) *ZendeskAuditLogsAuthConfig`

NewZendeskAuditLogsAuthConfig instantiates a new ZendeskAuditLogsAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewZendeskAuditLogsAuthConfigWithDefaults

`func NewZendeskAuditLogsAuthConfigWithDefaults() *ZendeskAuditLogsAuthConfig`

NewZendeskAuditLogsAuthConfigWithDefaults instantiates a new ZendeskAuditLogsAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiAuth

`func (o *ZendeskAuditLogsAuthConfig) GetApiAuth() ZendeskAuditLogsAPIAuthConfig`

GetApiAuth returns the ApiAuth field if non-nil, zero value otherwise.

### GetApiAuthOk

`func (o *ZendeskAuditLogsAuthConfig) GetApiAuthOk() (*ZendeskAuditLogsAPIAuthConfig, bool)`

GetApiAuthOk returns a tuple with the ApiAuth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiAuth

`func (o *ZendeskAuditLogsAuthConfig) SetApiAuth(v ZendeskAuditLogsAPIAuthConfig)`

SetApiAuth sets ApiAuth field to given value.

### HasApiAuth

`func (o *ZendeskAuditLogsAuthConfig) HasApiAuth() bool`

HasApiAuth returns a boolean if a field has been set.

### GetAuthType

`func (o *ZendeskAuditLogsAuthConfig) GetAuthType() ZendeskAuditLogsAuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *ZendeskAuditLogsAuthConfig) GetAuthTypeOk() (*ZendeskAuditLogsAuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *ZendeskAuditLogsAuthConfig) SetAuthType(v ZendeskAuditLogsAuthType)`

SetAuthType sets AuthType field to given value.


### GetClientCredentials

`func (o *ZendeskAuditLogsAuthConfig) GetClientCredentials() ZendeskAuditLogsClientCredentialsAuthConfig`

GetClientCredentials returns the ClientCredentials field if non-nil, zero value otherwise.

### GetClientCredentialsOk

`func (o *ZendeskAuditLogsAuthConfig) GetClientCredentialsOk() (*ZendeskAuditLogsClientCredentialsAuthConfig, bool)`

GetClientCredentialsOk returns a tuple with the ClientCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientCredentials

`func (o *ZendeskAuditLogsAuthConfig) SetClientCredentials(v ZendeskAuditLogsClientCredentialsAuthConfig)`

SetClientCredentials sets ClientCredentials field to given value.

### HasClientCredentials

`func (o *ZendeskAuditLogsAuthConfig) HasClientCredentials() bool`

HasClientCredentials returns a boolean if a field has been set.

### GetOauth

`func (o *ZendeskAuditLogsAuthConfig) GetOauth() ZendeskAuditLogsOAuthConfig`

GetOauth returns the Oauth field if non-nil, zero value otherwise.

### GetOauthOk

`func (o *ZendeskAuditLogsAuthConfig) GetOauthOk() (*ZendeskAuditLogsOAuthConfig, bool)`

GetOauthOk returns a tuple with the Oauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauth

`func (o *ZendeskAuditLogsAuthConfig) SetOauth(v ZendeskAuditLogsOAuthConfig)`

SetOauth sets Oauth field to given value.

### HasOauth

`func (o *ZendeskAuditLogsAuthConfig) HasOauth() bool`

HasOauth returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


