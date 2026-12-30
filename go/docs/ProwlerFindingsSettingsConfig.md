# ProwlerFindingsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProviderType** | Pointer to **[]string** | Filter findings by cloud provider type. Valid values: alibabacloud, aws, azure, cloudflare, gcp, github, googleworkspace, iac, image, kubernetes, m365, mongodbatlas, openstack, oraclecloud. | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**Severity** | Pointer to **[]string** | Filter findings by severity. Valid values: critical, high, medium, low, informational. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewProwlerFindingsSettingsConfig

`func NewProwlerFindingsSettingsConfig() *ProwlerFindingsSettingsConfig`

NewProwlerFindingsSettingsConfig instantiates a new ProwlerFindingsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProwlerFindingsSettingsConfigWithDefaults

`func NewProwlerFindingsSettingsConfigWithDefaults() *ProwlerFindingsSettingsConfig`

NewProwlerFindingsSettingsConfigWithDefaults instantiates a new ProwlerFindingsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProviderType

`func (o *ProwlerFindingsSettingsConfig) GetProviderType() []string`

GetProviderType returns the ProviderType field if non-nil, zero value otherwise.

### GetProviderTypeOk

`func (o *ProwlerFindingsSettingsConfig) GetProviderTypeOk() (*[]string, bool)`

GetProviderTypeOk returns a tuple with the ProviderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderType

`func (o *ProwlerFindingsSettingsConfig) SetProviderType(v []string)`

SetProviderType sets ProviderType field to given value.

### HasProviderType

`func (o *ProwlerFindingsSettingsConfig) HasProviderType() bool`

HasProviderType returns a boolean if a field has been set.

### GetRateLimit

`func (o *ProwlerFindingsSettingsConfig) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *ProwlerFindingsSettingsConfig) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *ProwlerFindingsSettingsConfig) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *ProwlerFindingsSettingsConfig) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetSeverity

`func (o *ProwlerFindingsSettingsConfig) GetSeverity() []string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *ProwlerFindingsSettingsConfig) GetSeverityOk() (*[]string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *ProwlerFindingsSettingsConfig) SetSeverity(v []string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *ProwlerFindingsSettingsConfig) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *ProwlerFindingsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ProwlerFindingsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ProwlerFindingsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ProwlerFindingsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


