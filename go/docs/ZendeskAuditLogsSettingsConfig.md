# ZendeskAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Auth** | [**ZendeskAuditLogsAuthConfig**](ZendeskAuditLogsAuthConfig.md) |  | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SubDomain** | **string** | This is the subdomain found in your Zendesk account URL For example, if the URL is https://demo.zendesk.com then the subdomain will be demo | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewZendeskAuditLogsSettingsConfig

`func NewZendeskAuditLogsSettingsConfig(auth ZendeskAuditLogsAuthConfig, subDomain string, ) *ZendeskAuditLogsSettingsConfig`

NewZendeskAuditLogsSettingsConfig instantiates a new ZendeskAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewZendeskAuditLogsSettingsConfigWithDefaults

`func NewZendeskAuditLogsSettingsConfigWithDefaults() *ZendeskAuditLogsSettingsConfig`

NewZendeskAuditLogsSettingsConfigWithDefaults instantiates a new ZendeskAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuth

`func (o *ZendeskAuditLogsSettingsConfig) GetAuth() ZendeskAuditLogsAuthConfig`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *ZendeskAuditLogsSettingsConfig) GetAuthOk() (*ZendeskAuditLogsAuthConfig, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *ZendeskAuditLogsSettingsConfig) SetAuth(v ZendeskAuditLogsAuthConfig)`

SetAuth sets Auth field to given value.


### GetRateLimit

`func (o *ZendeskAuditLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *ZendeskAuditLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *ZendeskAuditLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *ZendeskAuditLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSubDomain

`func (o *ZendeskAuditLogsSettingsConfig) GetSubDomain() string`

GetSubDomain returns the SubDomain field if non-nil, zero value otherwise.

### GetSubDomainOk

`func (o *ZendeskAuditLogsSettingsConfig) GetSubDomainOk() (*string, bool)`

GetSubDomainOk returns a tuple with the SubDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubDomain

`func (o *ZendeskAuditLogsSettingsConfig) SetSubDomain(v string)`

SetSubDomain sets SubDomain field to given value.


### GetUseSyntheticData

`func (o *ZendeskAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ZendeskAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ZendeskAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ZendeskAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


