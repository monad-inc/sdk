# OracleOciLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. Unset starts from when the input is created. | [optional] 
**CompartmentOcid** | **string** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**Fingerprint** | **string** | Fingerprint of the uploaded API signing key. | 
**IngestionDelay** | Pointer to **int32** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. | [optional] 
**LogGroupOcid** | Pointer to **string** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. | [optional] 
**LogOcid** | Pointer to **string** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. | [optional] 
**PrivateKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**PrivateKeyPassphrase** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**QueryFilter** | Pointer to **string** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Region** | **string** | OCI region identifier the Logging Search endpoint is resolved from. | 
**TenancyOcid** | **string** | OCID of the tenancy the API signing key belongs to. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserOcid** | **string** | OCID of the API user the signing key is registered against. | 

## Methods

### NewOracleOciLogsSettingsConfig

`func NewOracleOciLogsSettingsConfig(compartmentOcid string, fingerprint string, privateKey ModelsSecret, region string, tenancyOcid string, userOcid string, ) *OracleOciLogsSettingsConfig`

NewOracleOciLogsSettingsConfig instantiates a new OracleOciLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOracleOciLogsSettingsConfigWithDefaults

`func NewOracleOciLogsSettingsConfigWithDefaults() *OracleOciLogsSettingsConfig`

NewOracleOciLogsSettingsConfigWithDefaults instantiates a new OracleOciLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *OracleOciLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *OracleOciLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *OracleOciLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *OracleOciLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetCompartmentOcid

`func (o *OracleOciLogsSettingsConfig) GetCompartmentOcid() string`

GetCompartmentOcid returns the CompartmentOcid field if non-nil, zero value otherwise.

### GetCompartmentOcidOk

`func (o *OracleOciLogsSettingsConfig) GetCompartmentOcidOk() (*string, bool)`

GetCompartmentOcidOk returns a tuple with the CompartmentOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompartmentOcid

`func (o *OracleOciLogsSettingsConfig) SetCompartmentOcid(v string)`

SetCompartmentOcid sets CompartmentOcid field to given value.


### GetFingerprint

`func (o *OracleOciLogsSettingsConfig) GetFingerprint() string`

GetFingerprint returns the Fingerprint field if non-nil, zero value otherwise.

### GetFingerprintOk

`func (o *OracleOciLogsSettingsConfig) GetFingerprintOk() (*string, bool)`

GetFingerprintOk returns a tuple with the Fingerprint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFingerprint

`func (o *OracleOciLogsSettingsConfig) SetFingerprint(v string)`

SetFingerprint sets Fingerprint field to given value.


### GetIngestionDelay

`func (o *OracleOciLogsSettingsConfig) GetIngestionDelay() int32`

GetIngestionDelay returns the IngestionDelay field if non-nil, zero value otherwise.

### GetIngestionDelayOk

`func (o *OracleOciLogsSettingsConfig) GetIngestionDelayOk() (*int32, bool)`

GetIngestionDelayOk returns a tuple with the IngestionDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionDelay

`func (o *OracleOciLogsSettingsConfig) SetIngestionDelay(v int32)`

SetIngestionDelay sets IngestionDelay field to given value.

### HasIngestionDelay

`func (o *OracleOciLogsSettingsConfig) HasIngestionDelay() bool`

HasIngestionDelay returns a boolean if a field has been set.

### GetLogGroupOcid

`func (o *OracleOciLogsSettingsConfig) GetLogGroupOcid() string`

GetLogGroupOcid returns the LogGroupOcid field if non-nil, zero value otherwise.

### GetLogGroupOcidOk

`func (o *OracleOciLogsSettingsConfig) GetLogGroupOcidOk() (*string, bool)`

GetLogGroupOcidOk returns a tuple with the LogGroupOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupOcid

`func (o *OracleOciLogsSettingsConfig) SetLogGroupOcid(v string)`

SetLogGroupOcid sets LogGroupOcid field to given value.

### HasLogGroupOcid

`func (o *OracleOciLogsSettingsConfig) HasLogGroupOcid() bool`

HasLogGroupOcid returns a boolean if a field has been set.

### GetLogOcid

`func (o *OracleOciLogsSettingsConfig) GetLogOcid() string`

GetLogOcid returns the LogOcid field if non-nil, zero value otherwise.

### GetLogOcidOk

`func (o *OracleOciLogsSettingsConfig) GetLogOcidOk() (*string, bool)`

GetLogOcidOk returns a tuple with the LogOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogOcid

`func (o *OracleOciLogsSettingsConfig) SetLogOcid(v string)`

SetLogOcid sets LogOcid field to given value.

### HasLogOcid

`func (o *OracleOciLogsSettingsConfig) HasLogOcid() bool`

HasLogOcid returns a boolean if a field has been set.

### GetPrivateKey

`func (o *OracleOciLogsSettingsConfig) GetPrivateKey() ModelsSecret`

GetPrivateKey returns the PrivateKey field if non-nil, zero value otherwise.

### GetPrivateKeyOk

`func (o *OracleOciLogsSettingsConfig) GetPrivateKeyOk() (*ModelsSecret, bool)`

GetPrivateKeyOk returns a tuple with the PrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKey

`func (o *OracleOciLogsSettingsConfig) SetPrivateKey(v ModelsSecret)`

SetPrivateKey sets PrivateKey field to given value.


### GetPrivateKeyPassphrase

`func (o *OracleOciLogsSettingsConfig) GetPrivateKeyPassphrase() ModelsSecret`

GetPrivateKeyPassphrase returns the PrivateKeyPassphrase field if non-nil, zero value otherwise.

### GetPrivateKeyPassphraseOk

`func (o *OracleOciLogsSettingsConfig) GetPrivateKeyPassphraseOk() (*ModelsSecret, bool)`

GetPrivateKeyPassphraseOk returns a tuple with the PrivateKeyPassphrase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKeyPassphrase

`func (o *OracleOciLogsSettingsConfig) SetPrivateKeyPassphrase(v ModelsSecret)`

SetPrivateKeyPassphrase sets PrivateKeyPassphrase field to given value.

### HasPrivateKeyPassphrase

`func (o *OracleOciLogsSettingsConfig) HasPrivateKeyPassphrase() bool`

HasPrivateKeyPassphrase returns a boolean if a field has been set.

### GetQueryFilter

`func (o *OracleOciLogsSettingsConfig) GetQueryFilter() string`

GetQueryFilter returns the QueryFilter field if non-nil, zero value otherwise.

### GetQueryFilterOk

`func (o *OracleOciLogsSettingsConfig) GetQueryFilterOk() (*string, bool)`

GetQueryFilterOk returns a tuple with the QueryFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryFilter

`func (o *OracleOciLogsSettingsConfig) SetQueryFilter(v string)`

SetQueryFilter sets QueryFilter field to given value.

### HasQueryFilter

`func (o *OracleOciLogsSettingsConfig) HasQueryFilter() bool`

HasQueryFilter returns a boolean if a field has been set.

### GetRateLimit

`func (o *OracleOciLogsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *OracleOciLogsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *OracleOciLogsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *OracleOciLogsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetRegion

`func (o *OracleOciLogsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *OracleOciLogsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *OracleOciLogsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetTenancyOcid

`func (o *OracleOciLogsSettingsConfig) GetTenancyOcid() string`

GetTenancyOcid returns the TenancyOcid field if non-nil, zero value otherwise.

### GetTenancyOcidOk

`func (o *OracleOciLogsSettingsConfig) GetTenancyOcidOk() (*string, bool)`

GetTenancyOcidOk returns a tuple with the TenancyOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenancyOcid

`func (o *OracleOciLogsSettingsConfig) SetTenancyOcid(v string)`

SetTenancyOcid sets TenancyOcid field to given value.


### GetUseSyntheticData

`func (o *OracleOciLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *OracleOciLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *OracleOciLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *OracleOciLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserOcid

`func (o *OracleOciLogsSettingsConfig) GetUserOcid() string`

GetUserOcid returns the UserOcid field if non-nil, zero value otherwise.

### GetUserOcidOk

`func (o *OracleOciLogsSettingsConfig) GetUserOcidOk() (*string, bool)`

GetUserOcidOk returns a tuple with the UserOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserOcid

`func (o *OracleOciLogsSettingsConfig) SetUserOcid(v string)`

SetUserOcid sets UserOcid field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


