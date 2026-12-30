# UpwindSecurityConfigurationFindingsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | The date to start fetching configuration findings from (RFC3339). If not specified, no past records will be fetched. | [optional] 
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**OrganizationId** | **string** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**Region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**SeverityFilter** | Pointer to **[]string** | Optional filter: restrict returned findings to the specified severity levels. | [optional] 
**StatusFilter** | Pointer to **[]string** | Optional filter: restrict returned findings to the specified statuses (pass/fail). | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewUpwindSecurityConfigurationFindingsSettingsConfig

`func NewUpwindSecurityConfigurationFindingsSettingsConfig(clientId ModelsSecret, clientSecret ModelsSecret, organizationId string, region UpwindRegion, ) *UpwindSecurityConfigurationFindingsSettingsConfig`

NewUpwindSecurityConfigurationFindingsSettingsConfig instantiates a new UpwindSecurityConfigurationFindingsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpwindSecurityConfigurationFindingsSettingsConfigWithDefaults

`func NewUpwindSecurityConfigurationFindingsSettingsConfigWithDefaults() *UpwindSecurityConfigurationFindingsSettingsConfig`

NewUpwindSecurityConfigurationFindingsSettingsConfigWithDefaults instantiates a new UpwindSecurityConfigurationFindingsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetOrganizationId

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRegion

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetRegion() UpwindRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetRegionOk() (*UpwindRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetRegion(v UpwindRegion)`

SetRegion sets Region field to given value.


### GetSeverityFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetSeverityFilter() []string`

GetSeverityFilter returns the SeverityFilter field if non-nil, zero value otherwise.

### GetSeverityFilterOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetSeverityFilterOk() (*[]string, bool)`

GetSeverityFilterOk returns a tuple with the SeverityFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverityFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetSeverityFilter(v []string)`

SetSeverityFilter sets SeverityFilter field to given value.

### HasSeverityFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) HasSeverityFilter() bool`

HasSeverityFilter returns a boolean if a field has been set.

### GetStatusFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetStatusFilter() []string`

GetStatusFilter returns the StatusFilter field if non-nil, zero value otherwise.

### GetStatusFilterOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetStatusFilterOk() (*[]string, bool)`

GetStatusFilterOk returns a tuple with the StatusFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetStatusFilter(v []string)`

SetStatusFilter sets StatusFilter field to given value.

### HasStatusFilter

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) HasStatusFilter() bool`

HasStatusFilter returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *UpwindSecurityConfigurationFindingsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


