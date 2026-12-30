# IdiraDetailedRawEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | The date to start fetching events from (RFC3339). If not specified, defaults to the last 24 hours on first run. | [optional] 
**ClientId** | **string** | OAuth2 client ID — the service user&#39;s username sent as HTTP Basic auth to the token endpoint. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**EpmHost** | **string** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. | 
**EventTypes** | Pointer to [**[]IdiraDetailedRawEventsEventType**](IdiraDetailedRawEventsEventType.md) | Optional list of event types to fetch. When empty, events of every type are returned, including events not tied to a policy. | [optional] 
**IdentityHost** | **string** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. | 
**OauthAppId** | **string** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. | 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SetIds** | Pointer to **[]string** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewIdiraDetailedRawEventsSettingsConfig

`func NewIdiraDetailedRawEventsSettingsConfig(clientId string, clientSecret ModelsSecret, epmHost string, identityHost string, oauthAppId string, ) *IdiraDetailedRawEventsSettingsConfig`

NewIdiraDetailedRawEventsSettingsConfig instantiates a new IdiraDetailedRawEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIdiraDetailedRawEventsSettingsConfigWithDefaults

`func NewIdiraDetailedRawEventsSettingsConfigWithDefaults() *IdiraDetailedRawEventsSettingsConfig`

NewIdiraDetailedRawEventsSettingsConfigWithDefaults instantiates a new IdiraDetailedRawEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *IdiraDetailedRawEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *IdiraDetailedRawEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *IdiraDetailedRawEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *IdiraDetailedRawEventsSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *IdiraDetailedRawEventsSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *IdiraDetailedRawEventsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *IdiraDetailedRawEventsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetEpmHost

`func (o *IdiraDetailedRawEventsSettingsConfig) GetEpmHost() string`

GetEpmHost returns the EpmHost field if non-nil, zero value otherwise.

### GetEpmHostOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetEpmHostOk() (*string, bool)`

GetEpmHostOk returns a tuple with the EpmHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEpmHost

`func (o *IdiraDetailedRawEventsSettingsConfig) SetEpmHost(v string)`

SetEpmHost sets EpmHost field to given value.


### GetEventTypes

`func (o *IdiraDetailedRawEventsSettingsConfig) GetEventTypes() []IdiraDetailedRawEventsEventType`

GetEventTypes returns the EventTypes field if non-nil, zero value otherwise.

### GetEventTypesOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetEventTypesOk() (*[]IdiraDetailedRawEventsEventType, bool)`

GetEventTypesOk returns a tuple with the EventTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTypes

`func (o *IdiraDetailedRawEventsSettingsConfig) SetEventTypes(v []IdiraDetailedRawEventsEventType)`

SetEventTypes sets EventTypes field to given value.

### HasEventTypes

`func (o *IdiraDetailedRawEventsSettingsConfig) HasEventTypes() bool`

HasEventTypes returns a boolean if a field has been set.

### GetIdentityHost

`func (o *IdiraDetailedRawEventsSettingsConfig) GetIdentityHost() string`

GetIdentityHost returns the IdentityHost field if non-nil, zero value otherwise.

### GetIdentityHostOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetIdentityHostOk() (*string, bool)`

GetIdentityHostOk returns a tuple with the IdentityHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityHost

`func (o *IdiraDetailedRawEventsSettingsConfig) SetIdentityHost(v string)`

SetIdentityHost sets IdentityHost field to given value.


### GetOauthAppId

`func (o *IdiraDetailedRawEventsSettingsConfig) GetOauthAppId() string`

GetOauthAppId returns the OauthAppId field if non-nil, zero value otherwise.

### GetOauthAppIdOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetOauthAppIdOk() (*string, bool)`

GetOauthAppIdOk returns a tuple with the OauthAppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthAppId

`func (o *IdiraDetailedRawEventsSettingsConfig) SetOauthAppId(v string)`

SetOauthAppId sets OauthAppId field to given value.


### GetRateLimit

`func (o *IdiraDetailedRawEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *IdiraDetailedRawEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *IdiraDetailedRawEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSetIds

`func (o *IdiraDetailedRawEventsSettingsConfig) GetSetIds() []string`

GetSetIds returns the SetIds field if non-nil, zero value otherwise.

### GetSetIdsOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetSetIdsOk() (*[]string, bool)`

GetSetIdsOk returns a tuple with the SetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetIds

`func (o *IdiraDetailedRawEventsSettingsConfig) SetSetIds(v []string)`

SetSetIds sets SetIds field to given value.

### HasSetIds

`func (o *IdiraDetailedRawEventsSettingsConfig) HasSetIds() bool`

HasSetIds returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *IdiraDetailedRawEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IdiraDetailedRawEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IdiraDetailedRawEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IdiraDetailedRawEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


