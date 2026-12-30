# ProofpointSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiToken** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching from on the first run (RFC 3339); empty starts from the first run. | [optional] 
**Region** | **string** | Region the tenant is hosted in; selects the API host (EU: tessian-platform.com, US: tessian-app.com). | 
**Subdomain** | **string** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of calling the API. | [optional] 

## Methods

### NewProofpointSettingsConfig

`func NewProofpointSettingsConfig(apiToken ModelsSecret, region string, subdomain string, ) *ProofpointSettingsConfig`

NewProofpointSettingsConfig instantiates a new ProofpointSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProofpointSettingsConfigWithDefaults

`func NewProofpointSettingsConfigWithDefaults() *ProofpointSettingsConfig`

NewProofpointSettingsConfigWithDefaults instantiates a new ProofpointSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiToken

`func (o *ProofpointSettingsConfig) GetApiToken() ModelsSecret`

GetApiToken returns the ApiToken field if non-nil, zero value otherwise.

### GetApiTokenOk

`func (o *ProofpointSettingsConfig) GetApiTokenOk() (*ModelsSecret, bool)`

GetApiTokenOk returns a tuple with the ApiToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiToken

`func (o *ProofpointSettingsConfig) SetApiToken(v ModelsSecret)`

SetApiToken sets ApiToken field to given value.


### GetBackfillStartTime

`func (o *ProofpointSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *ProofpointSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *ProofpointSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *ProofpointSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRegion

`func (o *ProofpointSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *ProofpointSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *ProofpointSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetSubdomain

`func (o *ProofpointSettingsConfig) GetSubdomain() string`

GetSubdomain returns the Subdomain field if non-nil, zero value otherwise.

### GetSubdomainOk

`func (o *ProofpointSettingsConfig) GetSubdomainOk() (*string, bool)`

GetSubdomainOk returns a tuple with the Subdomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubdomain

`func (o *ProofpointSettingsConfig) SetSubdomain(v string)`

SetSubdomain sets Subdomain field to given value.


### GetUseSyntheticData

`func (o *ProofpointSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ProofpointSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ProofpointSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ProofpointSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


