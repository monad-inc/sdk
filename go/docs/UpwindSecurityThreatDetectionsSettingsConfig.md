# UpwindSecurityThreatDetectionsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | The date to start fetching threat detections from (RFC3339). If not specified, no past records will be fetched. | [optional] 
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**EnrichDetails** | Pointer to **bool** | Fetch each detection&#39;s detail record and add it under detail_record. | [optional] 
**OrganizationId** | **string** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**Region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**Severity** | Pointer to **string** | Optional filter: only collect detections of this severity. The API accepts one severity per request. | [optional] 
**StatusFilter** | Pointer to **[]string** | Optional filter: restrict returned detections to the specified statuses. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewUpwindSecurityThreatDetectionsSettingsConfig

`func NewUpwindSecurityThreatDetectionsSettingsConfig(clientId ModelsSecret, clientSecret ModelsSecret, organizationId string, region UpwindRegion, ) *UpwindSecurityThreatDetectionsSettingsConfig`

NewUpwindSecurityThreatDetectionsSettingsConfig instantiates a new UpwindSecurityThreatDetectionsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpwindSecurityThreatDetectionsSettingsConfigWithDefaults

`func NewUpwindSecurityThreatDetectionsSettingsConfigWithDefaults() *UpwindSecurityThreatDetectionsSettingsConfig`

NewUpwindSecurityThreatDetectionsSettingsConfigWithDefaults instantiates a new UpwindSecurityThreatDetectionsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetEnrichDetails

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetEnrichDetails() bool`

GetEnrichDetails returns the EnrichDetails field if non-nil, zero value otherwise.

### GetEnrichDetailsOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetEnrichDetailsOk() (*bool, bool)`

GetEnrichDetailsOk returns a tuple with the EnrichDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnrichDetails

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetEnrichDetails(v bool)`

SetEnrichDetails sets EnrichDetails field to given value.

### HasEnrichDetails

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) HasEnrichDetails() bool`

HasEnrichDetails returns a boolean if a field has been set.

### GetOrganizationId

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRegion

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetRegion() UpwindRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetRegionOk() (*UpwindRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetRegion(v UpwindRegion)`

SetRegion sets Region field to given value.


### GetSeverity

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetStatusFilter

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetStatusFilter() []string`

GetStatusFilter returns the StatusFilter field if non-nil, zero value otherwise.

### GetStatusFilterOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetStatusFilterOk() (*[]string, bool)`

GetStatusFilterOk returns a tuple with the StatusFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusFilter

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetStatusFilter(v []string)`

SetStatusFilter sets StatusFilter field to given value.

### HasStatusFilter

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) HasStatusFilter() bool`

HasStatusFilter returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *UpwindSecurityThreatDetectionsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


