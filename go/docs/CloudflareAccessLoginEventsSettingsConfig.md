# CloudflareAccessLoginEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **string** | Cloudflare Account ID | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from (RFC3339 format) | [optional] 
**IdentityProviders** | Pointer to **[]string** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source | [optional] 

## Methods

### NewCloudflareAccessLoginEventsSettingsConfig

`func NewCloudflareAccessLoginEventsSettingsConfig() *CloudflareAccessLoginEventsSettingsConfig`

NewCloudflareAccessLoginEventsSettingsConfig instantiates a new CloudflareAccessLoginEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCloudflareAccessLoginEventsSettingsConfigWithDefaults

`func NewCloudflareAccessLoginEventsSettingsConfigWithDefaults() *CloudflareAccessLoginEventsSettingsConfig`

NewCloudflareAccessLoginEventsSettingsConfigWithDefaults instantiates a new CloudflareAccessLoginEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CloudflareAccessLoginEventsSettingsConfig) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CloudflareAccessLoginEventsSettingsConfig) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *CloudflareAccessLoginEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *CloudflareAccessLoginEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetIdentityProviders

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetIdentityProviders() []string`

GetIdentityProviders returns the IdentityProviders field if non-nil, zero value otherwise.

### GetIdentityProvidersOk

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetIdentityProvidersOk() (*[]string, bool)`

GetIdentityProvidersOk returns a tuple with the IdentityProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityProviders

`func (o *CloudflareAccessLoginEventsSettingsConfig) SetIdentityProviders(v []string)`

SetIdentityProviders sets IdentityProviders field to given value.

### HasIdentityProviders

`func (o *CloudflareAccessLoginEventsSettingsConfig) HasIdentityProviders() bool`

HasIdentityProviders returns a boolean if a field has been set.

### GetRateLimit

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *CloudflareAccessLoginEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *CloudflareAccessLoginEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *CloudflareAccessLoginEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *CloudflareAccessLoginEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *CloudflareAccessLoginEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


