# ClumioConsolidatedAlertsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlertStatus** | Pointer to **string** | Filter by alert status (active, cleared) | [optional] 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**ParentEntityId** | Pointer to **string** | The system-generated ID of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**ParentEntityType** | Pointer to **string** | The system-generated name of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**Region** | Pointer to **string** | The region associated with your Clumio account | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewClumioConsolidatedAlertsSettingsConfig

`func NewClumioConsolidatedAlertsSettingsConfig() *ClumioConsolidatedAlertsSettingsConfig`

NewClumioConsolidatedAlertsSettingsConfig instantiates a new ClumioConsolidatedAlertsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClumioConsolidatedAlertsSettingsConfigWithDefaults

`func NewClumioConsolidatedAlertsSettingsConfigWithDefaults() *ClumioConsolidatedAlertsSettingsConfig`

NewClumioConsolidatedAlertsSettingsConfigWithDefaults instantiates a new ClumioConsolidatedAlertsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlertStatus

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetAlertStatus() string`

GetAlertStatus returns the AlertStatus field if non-nil, zero value otherwise.

### GetAlertStatusOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetAlertStatusOk() (*string, bool)`

GetAlertStatusOk returns a tuple with the AlertStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertStatus

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetAlertStatus(v string)`

SetAlertStatus sets AlertStatus field to given value.

### HasAlertStatus

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasAlertStatus() bool`

HasAlertStatus returns a boolean if a field has been set.

### GetBackfillStartTime

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetParentEntityId

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetParentEntityId() string`

GetParentEntityId returns the ParentEntityId field if non-nil, zero value otherwise.

### GetParentEntityIdOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetParentEntityIdOk() (*string, bool)`

GetParentEntityIdOk returns a tuple with the ParentEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentEntityId

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetParentEntityId(v string)`

SetParentEntityId sets ParentEntityId field to given value.

### HasParentEntityId

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasParentEntityId() bool`

HasParentEntityId returns a boolean if a field has been set.

### GetParentEntityType

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetParentEntityType() string`

GetParentEntityType returns the ParentEntityType field if non-nil, zero value otherwise.

### GetParentEntityTypeOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetParentEntityTypeOk() (*string, bool)`

GetParentEntityTypeOk returns a tuple with the ParentEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentEntityType

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetParentEntityType(v string)`

SetParentEntityType sets ParentEntityType field to given value.

### HasParentEntityType

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasParentEntityType() bool`

HasParentEntityType returns a boolean if a field has been set.

### GetRegion

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ClumioConsolidatedAlertsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ClumioConsolidatedAlertsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ClumioConsolidatedAlertsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


