# WellsfargoSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountInfo** | **string** | Account Info - Colon separated strings containing Bank ID and Account Number | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**GatewayEntityId** | Pointer to **string** | Entity ID provided by Wells Fargo during initial company setup | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewWellsfargoSettingsConfig

`func NewWellsfargoSettingsConfig(accountInfo string, ) *WellsfargoSettingsConfig`

NewWellsfargoSettingsConfig instantiates a new WellsfargoSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWellsfargoSettingsConfigWithDefaults

`func NewWellsfargoSettingsConfigWithDefaults() *WellsfargoSettingsConfig`

NewWellsfargoSettingsConfigWithDefaults instantiates a new WellsfargoSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountInfo

`func (o *WellsfargoSettingsConfig) GetAccountInfo() string`

GetAccountInfo returns the AccountInfo field if non-nil, zero value otherwise.

### GetAccountInfoOk

`func (o *WellsfargoSettingsConfig) GetAccountInfoOk() (*string, bool)`

GetAccountInfoOk returns a tuple with the AccountInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountInfo

`func (o *WellsfargoSettingsConfig) SetAccountInfo(v string)`

SetAccountInfo sets AccountInfo field to given value.


### GetBackfillStartTime

`func (o *WellsfargoSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *WellsfargoSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *WellsfargoSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *WellsfargoSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetGatewayEntityId

`func (o *WellsfargoSettingsConfig) GetGatewayEntityId() string`

GetGatewayEntityId returns the GatewayEntityId field if non-nil, zero value otherwise.

### GetGatewayEntityIdOk

`func (o *WellsfargoSettingsConfig) GetGatewayEntityIdOk() (*string, bool)`

GetGatewayEntityIdOk returns a tuple with the GatewayEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGatewayEntityId

`func (o *WellsfargoSettingsConfig) SetGatewayEntityId(v string)`

SetGatewayEntityId sets GatewayEntityId field to given value.

### HasGatewayEntityId

`func (o *WellsfargoSettingsConfig) HasGatewayEntityId() bool`

HasGatewayEntityId returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *WellsfargoSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *WellsfargoSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *WellsfargoSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *WellsfargoSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


