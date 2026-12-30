# JamfComputersInventorySettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | **string** | Tenant base URL for the Jamf Pro instance (e.g. https://acme.jamfcloud.com). | 
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Cron** | **string** | Cron schedule for the inventory sync. Jamf recommends no more than one full sync per day. | 
**Sections** | Pointer to **[]string** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewJamfComputersInventorySettingsConfig

`func NewJamfComputersInventorySettingsConfig(baseUrl string, clientId ModelsSecret, clientSecret ModelsSecret, cron string, ) *JamfComputersInventorySettingsConfig`

NewJamfComputersInventorySettingsConfig instantiates a new JamfComputersInventorySettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJamfComputersInventorySettingsConfigWithDefaults

`func NewJamfComputersInventorySettingsConfigWithDefaults() *JamfComputersInventorySettingsConfig`

NewJamfComputersInventorySettingsConfigWithDefaults instantiates a new JamfComputersInventorySettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseUrl

`func (o *JamfComputersInventorySettingsConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *JamfComputersInventorySettingsConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *JamfComputersInventorySettingsConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetClientId

`func (o *JamfComputersInventorySettingsConfig) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *JamfComputersInventorySettingsConfig) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *JamfComputersInventorySettingsConfig) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *JamfComputersInventorySettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *JamfComputersInventorySettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *JamfComputersInventorySettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetCron

`func (o *JamfComputersInventorySettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *JamfComputersInventorySettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *JamfComputersInventorySettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetSections

`func (o *JamfComputersInventorySettingsConfig) GetSections() []string`

GetSections returns the Sections field if non-nil, zero value otherwise.

### GetSectionsOk

`func (o *JamfComputersInventorySettingsConfig) GetSectionsOk() (*[]string, bool)`

GetSectionsOk returns a tuple with the Sections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSections

`func (o *JamfComputersInventorySettingsConfig) SetSections(v []string)`

SetSections sets Sections field to given value.

### HasSections

`func (o *JamfComputersInventorySettingsConfig) HasSections() bool`

HasSections returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *JamfComputersInventorySettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *JamfComputersInventorySettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *JamfComputersInventorySettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *JamfComputersInventorySettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


