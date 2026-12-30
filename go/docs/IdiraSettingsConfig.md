# IdiraSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | The date to start fetching events from (RFC3339). If not specified, defaults to the last 24 hours on first run. | [optional] 
**ClientId** | **string** | OAuth2 client ID — the service user&#39;s username sent as HTTP Basic auth to the token endpoint. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**EpmHost** | **string** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. | 
**IdentityHost** | **string** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. | 
**OauthAppId** | **string** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SetIds** | Pointer to **[]string** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewIdiraSettingsConfig

`func NewIdiraSettingsConfig(clientId string, clientSecret ModelsSecret, epmHost string, identityHost string, oauthAppId string, ) *IdiraSettingsConfig`

NewIdiraSettingsConfig instantiates a new IdiraSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIdiraSettingsConfigWithDefaults

`func NewIdiraSettingsConfigWithDefaults() *IdiraSettingsConfig`

NewIdiraSettingsConfigWithDefaults instantiates a new IdiraSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *IdiraSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *IdiraSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *IdiraSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *IdiraSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *IdiraSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *IdiraSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *IdiraSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *IdiraSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *IdiraSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *IdiraSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetEpmHost

`func (o *IdiraSettingsConfig) GetEpmHost() string`

GetEpmHost returns the EpmHost field if non-nil, zero value otherwise.

### GetEpmHostOk

`func (o *IdiraSettingsConfig) GetEpmHostOk() (*string, bool)`

GetEpmHostOk returns a tuple with the EpmHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEpmHost

`func (o *IdiraSettingsConfig) SetEpmHost(v string)`

SetEpmHost sets EpmHost field to given value.


### GetIdentityHost

`func (o *IdiraSettingsConfig) GetIdentityHost() string`

GetIdentityHost returns the IdentityHost field if non-nil, zero value otherwise.

### GetIdentityHostOk

`func (o *IdiraSettingsConfig) GetIdentityHostOk() (*string, bool)`

GetIdentityHostOk returns a tuple with the IdentityHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityHost

`func (o *IdiraSettingsConfig) SetIdentityHost(v string)`

SetIdentityHost sets IdentityHost field to given value.


### GetOauthAppId

`func (o *IdiraSettingsConfig) GetOauthAppId() string`

GetOauthAppId returns the OauthAppId field if non-nil, zero value otherwise.

### GetOauthAppIdOk

`func (o *IdiraSettingsConfig) GetOauthAppIdOk() (*string, bool)`

GetOauthAppIdOk returns a tuple with the OauthAppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthAppId

`func (o *IdiraSettingsConfig) SetOauthAppId(v string)`

SetOauthAppId sets OauthAppId field to given value.


### GetRateLimit

`func (o *IdiraSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *IdiraSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *IdiraSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *IdiraSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSetIds

`func (o *IdiraSettingsConfig) GetSetIds() []string`

GetSetIds returns the SetIds field if non-nil, zero value otherwise.

### GetSetIdsOk

`func (o *IdiraSettingsConfig) GetSetIdsOk() (*[]string, bool)`

GetSetIdsOk returns a tuple with the SetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetIds

`func (o *IdiraSettingsConfig) SetSetIds(v []string)`

SetSetIds sets SetIds field to given value.

### HasSetIds

`func (o *IdiraSettingsConfig) HasSetIds() bool`

HasSetIds returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *IdiraSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IdiraSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IdiraSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IdiraSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


