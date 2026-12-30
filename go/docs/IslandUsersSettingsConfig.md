# IslandUsersSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Cron** | **string** |  | 
**Region** | [**IslandBrowserRegion**](IslandBrowserRegion.md) |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewIslandUsersSettingsConfig

`func NewIslandUsersSettingsConfig(apiKey ModelsSecret, cron string, region IslandBrowserRegion, ) *IslandUsersSettingsConfig`

NewIslandUsersSettingsConfig instantiates a new IslandUsersSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIslandUsersSettingsConfigWithDefaults

`func NewIslandUsersSettingsConfigWithDefaults() *IslandUsersSettingsConfig`

NewIslandUsersSettingsConfigWithDefaults instantiates a new IslandUsersSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *IslandUsersSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *IslandUsersSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *IslandUsersSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetCron

`func (o *IslandUsersSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *IslandUsersSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *IslandUsersSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetRegion

`func (o *IslandUsersSettingsConfig) GetRegion() IslandBrowserRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *IslandUsersSettingsConfig) GetRegionOk() (*IslandBrowserRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *IslandUsersSettingsConfig) SetRegion(v IslandBrowserRegion)`

SetRegion sets Region field to given value.


### GetUseSyntheticData

`func (o *IslandUsersSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IslandUsersSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IslandUsersSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IslandUsersSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


