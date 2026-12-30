# SplunkEnterpriseNotableEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cron** | **string** | Cron is the schedule for running the input. | 
**Host** | **string** | Host is the Splunk hostname without scheme (e.g., localhost or splunk.example.com). | 
**Port** | Pointer to **int32** | Port is the Splunk REST API port. Defaults to 8089 if not specified. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**SkipSslVerification** | Pointer to **bool** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. | [optional] 

## Methods

### NewSplunkEnterpriseNotableEventsSettingsConfig

`func NewSplunkEnterpriseNotableEventsSettingsConfig(cron string, host string, ) *SplunkEnterpriseNotableEventsSettingsConfig`

NewSplunkEnterpriseNotableEventsSettingsConfig instantiates a new SplunkEnterpriseNotableEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSplunkEnterpriseNotableEventsSettingsConfigWithDefaults

`func NewSplunkEnterpriseNotableEventsSettingsConfigWithDefaults() *SplunkEnterpriseNotableEventsSettingsConfig`

NewSplunkEnterpriseNotableEventsSettingsConfigWithDefaults instantiates a new SplunkEnterpriseNotableEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCron

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetHost

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) SetHost(v string)`

SetHost sets Host field to given value.


### GetPort

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetRateLimit

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSkipSslVerification

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetSkipSslVerification() bool`

GetSkipSslVerification returns the SkipSslVerification field if non-nil, zero value otherwise.

### GetSkipSslVerificationOk

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) GetSkipSslVerificationOk() (*bool, bool)`

GetSkipSslVerificationOk returns a tuple with the SkipSslVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipSslVerification

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) SetSkipSslVerification(v bool)`

SetSkipSslVerification sets SkipSslVerification field to given value.

### HasSkipSslVerification

`func (o *SplunkEnterpriseNotableEventsSettingsConfig) HasSkipSslVerification() bool`

HasSkipSslVerification returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


