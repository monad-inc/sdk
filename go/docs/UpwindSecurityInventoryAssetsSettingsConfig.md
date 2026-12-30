# UpwindSecurityInventoryAssetsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**CloudProvider** | **string** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. | 
**Cron** | **string** | Cron expression defining the polling interval (5-field, standard syntax). | 
**OrganizationId** | **string** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**Region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewUpwindSecurityInventoryAssetsSettingsConfig

`func NewUpwindSecurityInventoryAssetsSettingsConfig(clientId ModelsSecret, clientSecret ModelsSecret, cloudProvider string, cron string, organizationId string, region UpwindRegion, ) *UpwindSecurityInventoryAssetsSettingsConfig`

NewUpwindSecurityInventoryAssetsSettingsConfig instantiates a new UpwindSecurityInventoryAssetsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpwindSecurityInventoryAssetsSettingsConfigWithDefaults

`func NewUpwindSecurityInventoryAssetsSettingsConfigWithDefaults() *UpwindSecurityInventoryAssetsSettingsConfig`

NewUpwindSecurityInventoryAssetsSettingsConfigWithDefaults instantiates a new UpwindSecurityInventoryAssetsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetClientId() ModelsSecret`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetClientIdOk() (*ModelsSecret, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetClientId(v ModelsSecret)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetCloudProvider

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetCloudProvider() string`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetCloudProviderOk() (*string, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetCloudProvider(v string)`

SetCloudProvider sets CloudProvider field to given value.


### GetCron

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetOrganizationId

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetRegion

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetRegion() UpwindRegion`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetRegionOk() (*UpwindRegion, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetRegion(v UpwindRegion)`

SetRegion sets Region field to given value.


### GetUseSyntheticData

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *UpwindSecurityInventoryAssetsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


