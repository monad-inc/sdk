# AwsSqsS3BedrockInvocationLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DisableBodyInlining** | Pointer to **bool** | Off by default so a zero value inlines bodies. | [optional] 
**MaxInlineBodyBytes** | Pointer to **int32** | 0 means defaultMaxInlineBodyBytes. | [optional] 
**QueueUrl** | **string** |  | 
**Region** | **string** |  | 
**RoleArn** | Pointer to **string** |  | [optional] 
**UseFips** | Pointer to **bool** |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 
**UsesSns** | Pointer to **bool** |  | [optional] 
**WithMetadata** | Pointer to **bool** |  | [optional] 

## Methods

### NewAwsSqsS3BedrockInvocationLogsSettingsConfig

`func NewAwsSqsS3BedrockInvocationLogsSettingsConfig(queueUrl string, region string, ) *AwsSqsS3BedrockInvocationLogsSettingsConfig`

NewAwsSqsS3BedrockInvocationLogsSettingsConfig instantiates a new AwsSqsS3BedrockInvocationLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAwsSqsS3BedrockInvocationLogsSettingsConfigWithDefaults

`func NewAwsSqsS3BedrockInvocationLogsSettingsConfigWithDefaults() *AwsSqsS3BedrockInvocationLogsSettingsConfig`

NewAwsSqsS3BedrockInvocationLogsSettingsConfigWithDefaults instantiates a new AwsSqsS3BedrockInvocationLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDisableBodyInlining

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetDisableBodyInlining() bool`

GetDisableBodyInlining returns the DisableBodyInlining field if non-nil, zero value otherwise.

### GetDisableBodyInliningOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetDisableBodyInliningOk() (*bool, bool)`

GetDisableBodyInliningOk returns a tuple with the DisableBodyInlining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableBodyInlining

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetDisableBodyInlining(v bool)`

SetDisableBodyInlining sets DisableBodyInlining field to given value.

### HasDisableBodyInlining

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasDisableBodyInlining() bool`

HasDisableBodyInlining returns a boolean if a field has been set.

### GetMaxInlineBodyBytes

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetMaxInlineBodyBytes() int32`

GetMaxInlineBodyBytes returns the MaxInlineBodyBytes field if non-nil, zero value otherwise.

### GetMaxInlineBodyBytesOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetMaxInlineBodyBytesOk() (*int32, bool)`

GetMaxInlineBodyBytesOk returns a tuple with the MaxInlineBodyBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxInlineBodyBytes

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetMaxInlineBodyBytes(v int32)`

SetMaxInlineBodyBytes sets MaxInlineBodyBytes field to given value.

### HasMaxInlineBodyBytes

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasMaxInlineBodyBytes() bool`

HasMaxInlineBodyBytes returns a boolean if a field has been set.

### GetQueueUrl

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.


### GetRegion

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetRoleArn

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetUseFips

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUseFips() bool`

GetUseFips returns the UseFips field if non-nil, zero value otherwise.

### GetUseFipsOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUseFipsOk() (*bool, bool)`

GetUseFipsOk returns a tuple with the UseFips field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseFips

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetUseFips(v bool)`

SetUseFips sets UseFips field to given value.

### HasUseFips

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasUseFips() bool`

HasUseFips returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUsesSns

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUsesSns() bool`

GetUsesSns returns the UsesSns field if non-nil, zero value otherwise.

### GetUsesSnsOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetUsesSnsOk() (*bool, bool)`

GetUsesSnsOk returns a tuple with the UsesSns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsesSns

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetUsesSns(v bool)`

SetUsesSns sets UsesSns field to given value.

### HasUsesSns

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasUsesSns() bool`

HasUsesSns returns a boolean if a field has been set.

### GetWithMetadata

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetWithMetadata() bool`

GetWithMetadata returns the WithMetadata field if non-nil, zero value otherwise.

### GetWithMetadataOk

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) GetWithMetadataOk() (*bool, bool)`

GetWithMetadataOk returns a tuple with the WithMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithMetadata

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) SetWithMetadata(v bool)`

SetWithMetadata sets WithMetadata field to given value.

### HasWithMetadata

`func (o *AwsSqsS3BedrockInvocationLogsSettingsConfig) HasWithMetadata() bool`

HasWithMetadata returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


