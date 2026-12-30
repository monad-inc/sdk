# BedrockInvocationLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** |  | [optional] 
**IngestionLagSeconds** | Pointer to **int32** |  | [optional] 
**LogGroupName** | Pointer to **string** |  | [optional] 
**Region** | **string** |  | 
**RoleArn** | Pointer to **string** |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewBedrockInvocationLogsSettingsConfig

`func NewBedrockInvocationLogsSettingsConfig(region string, ) *BedrockInvocationLogsSettingsConfig`

NewBedrockInvocationLogsSettingsConfig instantiates a new BedrockInvocationLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBedrockInvocationLogsSettingsConfigWithDefaults

`func NewBedrockInvocationLogsSettingsConfigWithDefaults() *BedrockInvocationLogsSettingsConfig`

NewBedrockInvocationLogsSettingsConfigWithDefaults instantiates a new BedrockInvocationLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *BedrockInvocationLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *BedrockInvocationLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *BedrockInvocationLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *BedrockInvocationLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetIngestionLagSeconds

`func (o *BedrockInvocationLogsSettingsConfig) GetIngestionLagSeconds() int32`

GetIngestionLagSeconds returns the IngestionLagSeconds field if non-nil, zero value otherwise.

### GetIngestionLagSecondsOk

`func (o *BedrockInvocationLogsSettingsConfig) GetIngestionLagSecondsOk() (*int32, bool)`

GetIngestionLagSecondsOk returns a tuple with the IngestionLagSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionLagSeconds

`func (o *BedrockInvocationLogsSettingsConfig) SetIngestionLagSeconds(v int32)`

SetIngestionLagSeconds sets IngestionLagSeconds field to given value.

### HasIngestionLagSeconds

`func (o *BedrockInvocationLogsSettingsConfig) HasIngestionLagSeconds() bool`

HasIngestionLagSeconds returns a boolean if a field has been set.

### GetLogGroupName

`func (o *BedrockInvocationLogsSettingsConfig) GetLogGroupName() string`

GetLogGroupName returns the LogGroupName field if non-nil, zero value otherwise.

### GetLogGroupNameOk

`func (o *BedrockInvocationLogsSettingsConfig) GetLogGroupNameOk() (*string, bool)`

GetLogGroupNameOk returns a tuple with the LogGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupName

`func (o *BedrockInvocationLogsSettingsConfig) SetLogGroupName(v string)`

SetLogGroupName sets LogGroupName field to given value.

### HasLogGroupName

`func (o *BedrockInvocationLogsSettingsConfig) HasLogGroupName() bool`

HasLogGroupName returns a boolean if a field has been set.

### GetRegion

`func (o *BedrockInvocationLogsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *BedrockInvocationLogsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *BedrockInvocationLogsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetRoleArn

`func (o *BedrockInvocationLogsSettingsConfig) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *BedrockInvocationLogsSettingsConfig) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *BedrockInvocationLogsSettingsConfig) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *BedrockInvocationLogsSettingsConfig) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *BedrockInvocationLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *BedrockInvocationLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *BedrockInvocationLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *BedrockInvocationLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


