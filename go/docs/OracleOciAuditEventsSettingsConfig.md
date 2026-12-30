# OracleOciAuditEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. OCI Audit retains events for one year. | [optional] 
**CompartmentOcid** | **string** | OCID of the compartment whose _Audit log group is searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**EventTypes** | **[]string** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. | 
**Fingerprint** | **string** | Fingerprint of the uploaded API signing key. | 
**PrivateKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**PrivateKeyPassphrase** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Region** | **string** | OCI region identifier the Logging Search endpoint is resolved from. | 
**TenancyOcid** | **string** | OCID of the tenancy the API signing key belongs to. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserOcid** | **string** | OCID of the API user the signing key is registered against. | 

## Methods

### NewOracleOciAuditEventsSettingsConfig

`func NewOracleOciAuditEventsSettingsConfig(compartmentOcid string, eventTypes []string, fingerprint string, privateKey ModelsSecret, region string, tenancyOcid string, userOcid string, ) *OracleOciAuditEventsSettingsConfig`

NewOracleOciAuditEventsSettingsConfig instantiates a new OracleOciAuditEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOracleOciAuditEventsSettingsConfigWithDefaults

`func NewOracleOciAuditEventsSettingsConfigWithDefaults() *OracleOciAuditEventsSettingsConfig`

NewOracleOciAuditEventsSettingsConfigWithDefaults instantiates a new OracleOciAuditEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *OracleOciAuditEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *OracleOciAuditEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *OracleOciAuditEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *OracleOciAuditEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetCompartmentOcid

`func (o *OracleOciAuditEventsSettingsConfig) GetCompartmentOcid() string`

GetCompartmentOcid returns the CompartmentOcid field if non-nil, zero value otherwise.

### GetCompartmentOcidOk

`func (o *OracleOciAuditEventsSettingsConfig) GetCompartmentOcidOk() (*string, bool)`

GetCompartmentOcidOk returns a tuple with the CompartmentOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompartmentOcid

`func (o *OracleOciAuditEventsSettingsConfig) SetCompartmentOcid(v string)`

SetCompartmentOcid sets CompartmentOcid field to given value.


### GetEventTypes

`func (o *OracleOciAuditEventsSettingsConfig) GetEventTypes() []string`

GetEventTypes returns the EventTypes field if non-nil, zero value otherwise.

### GetEventTypesOk

`func (o *OracleOciAuditEventsSettingsConfig) GetEventTypesOk() (*[]string, bool)`

GetEventTypesOk returns a tuple with the EventTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTypes

`func (o *OracleOciAuditEventsSettingsConfig) SetEventTypes(v []string)`

SetEventTypes sets EventTypes field to given value.


### GetFingerprint

`func (o *OracleOciAuditEventsSettingsConfig) GetFingerprint() string`

GetFingerprint returns the Fingerprint field if non-nil, zero value otherwise.

### GetFingerprintOk

`func (o *OracleOciAuditEventsSettingsConfig) GetFingerprintOk() (*string, bool)`

GetFingerprintOk returns a tuple with the Fingerprint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFingerprint

`func (o *OracleOciAuditEventsSettingsConfig) SetFingerprint(v string)`

SetFingerprint sets Fingerprint field to given value.


### GetPrivateKey

`func (o *OracleOciAuditEventsSettingsConfig) GetPrivateKey() ModelsSecret`

GetPrivateKey returns the PrivateKey field if non-nil, zero value otherwise.

### GetPrivateKeyOk

`func (o *OracleOciAuditEventsSettingsConfig) GetPrivateKeyOk() (*ModelsSecret, bool)`

GetPrivateKeyOk returns a tuple with the PrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKey

`func (o *OracleOciAuditEventsSettingsConfig) SetPrivateKey(v ModelsSecret)`

SetPrivateKey sets PrivateKey field to given value.


### GetPrivateKeyPassphrase

`func (o *OracleOciAuditEventsSettingsConfig) GetPrivateKeyPassphrase() ModelsSecret`

GetPrivateKeyPassphrase returns the PrivateKeyPassphrase field if non-nil, zero value otherwise.

### GetPrivateKeyPassphraseOk

`func (o *OracleOciAuditEventsSettingsConfig) GetPrivateKeyPassphraseOk() (*ModelsSecret, bool)`

GetPrivateKeyPassphraseOk returns a tuple with the PrivateKeyPassphrase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKeyPassphrase

`func (o *OracleOciAuditEventsSettingsConfig) SetPrivateKeyPassphrase(v ModelsSecret)`

SetPrivateKeyPassphrase sets PrivateKeyPassphrase field to given value.

### HasPrivateKeyPassphrase

`func (o *OracleOciAuditEventsSettingsConfig) HasPrivateKeyPassphrase() bool`

HasPrivateKeyPassphrase returns a boolean if a field has been set.

### GetRateLimit

`func (o *OracleOciAuditEventsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *OracleOciAuditEventsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *OracleOciAuditEventsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *OracleOciAuditEventsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetRegion

`func (o *OracleOciAuditEventsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OracleOciAuditEventsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OracleOciAuditEventsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetTenancyOcid

`func (o *OracleOciAuditEventsSettingsConfig) GetTenancyOcid() string`

GetTenancyOcid returns the TenancyOcid field if non-nil, zero value otherwise.

### GetTenancyOcidOk

`func (o *OracleOciAuditEventsSettingsConfig) GetTenancyOcidOk() (*string, bool)`

GetTenancyOcidOk returns a tuple with the TenancyOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenancyOcid

`func (o *OracleOciAuditEventsSettingsConfig) SetTenancyOcid(v string)`

SetTenancyOcid sets TenancyOcid field to given value.


### GetUseSyntheticData

`func (o *OracleOciAuditEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *OracleOciAuditEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *OracleOciAuditEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *OracleOciAuditEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserOcid

`func (o *OracleOciAuditEventsSettingsConfig) GetUserOcid() string`

GetUserOcid returns the UserOcid field if non-nil, zero value otherwise.

### GetUserOcidOk

`func (o *OracleOciAuditEventsSettingsConfig) GetUserOcidOk() (*string, bool)`

GetUserOcidOk returns a tuple with the UserOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserOcid

`func (o *OracleOciAuditEventsSettingsConfig) SetUserOcid(v string)`

SetUserOcid sets UserOcid field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


