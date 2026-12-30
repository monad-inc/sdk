# IslandDevicesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Cron** | **string** |  | 
**Region** | [**IslandBrowserRegion**](IslandBrowserRegion.md) |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewIslandDevicesSettingsConfig

`func NewIslandDevicesSettingsConfig(apiKey ModelsSecret, cron string, region IslandBrowserRegion, ) *IslandDevicesSettingsConfig`

NewIslandDevicesSettingsConfig instantiates a new IslandDevicesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIslandDevicesSettingsConfigWithDefaults

`func NewIslandDevicesSettingsConfigWithDefaults() *IslandDevicesSettingsConfig`

NewIslandDevicesSettingsConfigWithDefaults instantiates a new IslandDevicesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *IslandDevicesSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *IslandDevicesSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *IslandDevicesSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetCron

`func (o *IslandDevicesSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *IslandDevicesSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *IslandDevicesSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetRegion

`func (o *IslandDevicesSettingsConfig) GetRegion() IslandBrowserRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *IslandDevicesSettingsConfig) GetRegionOk() (*IslandBrowserRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *IslandDevicesSettingsConfig) SetRegion(v IslandBrowserRegion)`

SetRegion sets Region field to given value.


### GetUseSyntheticData

`func (o *IslandDevicesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IslandDevicesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IslandDevicesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IslandDevicesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


