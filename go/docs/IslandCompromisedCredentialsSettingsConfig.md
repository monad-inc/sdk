# IslandCompromisedCredentialsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** |  | [optional] 
**Region** | [**IslandBrowserRegion**](IslandBrowserRegion.md) |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewIslandCompromisedCredentialsSettingsConfig

`func NewIslandCompromisedCredentialsSettingsConfig(apiKey ModelsSecret, region IslandBrowserRegion, ) *IslandCompromisedCredentialsSettingsConfig`

NewIslandCompromisedCredentialsSettingsConfig instantiates a new IslandCompromisedCredentialsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIslandCompromisedCredentialsSettingsConfigWithDefaults

`func NewIslandCompromisedCredentialsSettingsConfigWithDefaults() *IslandCompromisedCredentialsSettingsConfig`

NewIslandCompromisedCredentialsSettingsConfigWithDefaults instantiates a new IslandCompromisedCredentialsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *IslandCompromisedCredentialsSettingsConfig) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *IslandCompromisedCredentialsSettingsConfig) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *IslandCompromisedCredentialsSettingsConfig) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetBackfillStartTime

`func (o *IslandCompromisedCredentialsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *IslandCompromisedCredentialsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *IslandCompromisedCredentialsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *IslandCompromisedCredentialsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetRegion

`func (o *IslandCompromisedCredentialsSettingsConfig) GetRegion() IslandBrowserRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *IslandCompromisedCredentialsSettingsConfig) GetRegionOk() (*IslandBrowserRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *IslandCompromisedCredentialsSettingsConfig) SetRegion(v IslandBrowserRegion)`

SetRegion sets Region field to given value.


### GetUseSyntheticData

`func (o *IslandCompromisedCredentialsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IslandCompromisedCredentialsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IslandCompromisedCredentialsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IslandCompromisedCredentialsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


