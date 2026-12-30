# AwsConfigInventorySettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**AwsConfigInventoryAuthConfig**](AwsConfigInventoryAuthConfig.md) |  | [optional] 
**Cron** | Pointer to **string** | Cron string for scheduling the ingest of your input. eg: &#x60;0 0 * * *&#x60; - Daily at midnight, or &#x60;*_/15 * * * *&#x60; - Every 15 minutes | [optional] 
**Region** | **string** | The AWS region to query AWS Config in. | 
**ResourceTypes** | **[]string** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewAwsConfigInventorySettingsConfig

`func NewAwsConfigInventorySettingsConfig(region string, resourceTypes []string, ) *AwsConfigInventorySettingsConfig`

NewAwsConfigInventorySettingsConfig instantiates a new AwsConfigInventorySettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAwsConfigInventorySettingsConfigWithDefaults

`func NewAwsConfigInventorySettingsConfigWithDefaults() *AwsConfigInventorySettingsConfig`

NewAwsConfigInventorySettingsConfigWithDefaults instantiates a new AwsConfigInventorySettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *AwsConfigInventorySettingsConfig) GetAuthConfig() AwsConfigInventoryAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *AwsConfigInventorySettingsConfig) GetAuthConfigOk() (*AwsConfigInventoryAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *AwsConfigInventorySettingsConfig) SetAuthConfig(v AwsConfigInventoryAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *AwsConfigInventorySettingsConfig) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetCron

`func (o *AwsConfigInventorySettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *AwsConfigInventorySettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *AwsConfigInventorySettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.

### HasCron

`func (o *AwsConfigInventorySettingsConfig) HasCron() bool`

HasCron returns a boolean if a field has been set.

### GetRegion

`func (o *AwsConfigInventorySettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AwsConfigInventorySettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AwsConfigInventorySettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetResourceTypes

`func (o *AwsConfigInventorySettingsConfig) GetResourceTypes() []string`

GetResourceTypes returns the ResourceTypes field if non-nil, zero value otherwise.

### GetResourceTypesOk

`func (o *AwsConfigInventorySettingsConfig) GetResourceTypesOk() (*[]string, bool)`

GetResourceTypesOk returns a tuple with the ResourceTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceTypes

`func (o *AwsConfigInventorySettingsConfig) SetResourceTypes(v []string)`

SetResourceTypes sets ResourceTypes field to given value.


### GetUseSyntheticData

`func (o *AwsConfigInventorySettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AwsConfigInventorySettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AwsConfigInventorySettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AwsConfigInventorySettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


