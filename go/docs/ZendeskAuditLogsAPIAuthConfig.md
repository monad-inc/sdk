# ZendeskAuditLogsAPIAuthConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EmailAddress** | **string** | Email address of a Zendesk administrator. | 
**Token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Methods

### NewZendeskAuditLogsAPIAuthConfig

`func NewZendeskAuditLogsAPIAuthConfig(emailAddress string, token ModelsSecret, ) *ZendeskAuditLogsAPIAuthConfig`

NewZendeskAuditLogsAPIAuthConfig instantiates a new ZendeskAuditLogsAPIAuthConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewZendeskAuditLogsAPIAuthConfigWithDefaults

`func NewZendeskAuditLogsAPIAuthConfigWithDefaults() *ZendeskAuditLogsAPIAuthConfig`

NewZendeskAuditLogsAPIAuthConfigWithDefaults instantiates a new ZendeskAuditLogsAPIAuthConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEmailAddress

`func (o *ZendeskAuditLogsAPIAuthConfig) GetEmailAddress() string`

GetEmailAddress returns the EmailAddress field if non-nil, zero value otherwise.

### GetEmailAddressOk

`func (o *ZendeskAuditLogsAPIAuthConfig) GetEmailAddressOk() (*string, bool)`

GetEmailAddressOk returns a tuple with the EmailAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailAddress

`func (o *ZendeskAuditLogsAPIAuthConfig) SetEmailAddress(v string)`

SetEmailAddress sets EmailAddress field to given value.


### GetToken

`func (o *ZendeskAuditLogsAPIAuthConfig) GetToken() ModelsSecret`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ZendeskAuditLogsAPIAuthConfig) GetTokenOk() (*ModelsSecret, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ZendeskAuditLogsAPIAuthConfig) SetToken(v ModelsSecret)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


