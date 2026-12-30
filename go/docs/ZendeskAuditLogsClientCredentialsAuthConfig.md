# ZendeskAuditLogsClientCredentialsAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | **string** | Unique identifier of the Zendesk OAuth client. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Methods

### NewZendeskAuditLogsClientCredentialsAuthConfig

`func NewZendeskAuditLogsClientCredentialsAuthConfig(clientId string, clientSecret ModelsSecret, ) *ZendeskAuditLogsClientCredentialsAuthConfig`

NewZendeskAuditLogsClientCredentialsAuthConfig instantiates a new ZendeskAuditLogsClientCredentialsAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewZendeskAuditLogsClientCredentialsAuthConfigWithDefaults

`func NewZendeskAuditLogsClientCredentialsAuthConfigWithDefaults() *ZendeskAuditLogsClientCredentialsAuthConfig`

NewZendeskAuditLogsClientCredentialsAuthConfigWithDefaults instantiates a new ZendeskAuditLogsClientCredentialsAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *ZendeskAuditLogsClientCredentialsAuthConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


