# SqsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QueueUrl** | Pointer to **string** | The URL of the SQS queue to poll for messages. | [optional] 
**Region** | Pointer to **string** | The AWS region where the SQS queue is located. | [optional] 
**RoleArn** | Pointer to **string** | The ARN of the IAM role to assume for accessing the SQS queue. | [optional] 
**UseFips** | Pointer to **bool** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). | [optional] 

## Methods

### NewSqsSettingsConfig

`func NewSqsSettingsConfig() *SqsSettingsConfig`

NewSqsSettingsConfig instantiates a new SqsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSqsSettingsConfigWithDefaults

`func NewSqsSettingsConfigWithDefaults() *SqsSettingsConfig`

NewSqsSettingsConfigWithDefaults instantiates a new SqsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQueueUrl

`func (o *SqsSettingsConfig) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *SqsSettingsConfig) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *SqsSettingsConfig) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.

### HasQueueUrl

`func (o *SqsSettingsConfig) HasQueueUrl() bool`

HasQueueUrl returns a boolean if a field has been set.

### GetRegion

`func (o *SqsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *SqsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *SqsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *SqsSettingsConfig) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetRoleArn

`func (o *SqsSettingsConfig) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *SqsSettingsConfig) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *SqsSettingsConfig) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *SqsSettingsConfig) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetUseFips

`func (o *SqsSettingsConfig) GetUseFips() bool`

GetUseFips returns the UseFips field if non-nil, zero value otherwise.

### GetUseFipsOk

`func (o *SqsSettingsConfig) GetUseFipsOk() (*bool, bool)`

GetUseFipsOk returns a tuple with the UseFips field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseFips

`func (o *SqsSettingsConfig) SetUseFips(v bool)`

SetUseFips sets UseFips field to given value.

### HasUseFips

`func (o *SqsSettingsConfig) HasUseFips() bool`

HasUseFips returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


