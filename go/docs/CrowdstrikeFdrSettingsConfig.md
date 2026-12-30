# CrowdstrikeFdrSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AwsQueueUrl** | **string** | AWS SQS queue URL provided to you by the CrowdStrike Falcon console | 
**AwsRegionName** | **string** | Name of the region where the queue resides | 
**AwsS3Url** | **string** | The URL of the S3 bucket | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**VisibilityTimeout** | Pointer to **int32** | Time in seconds before a message is returned back to the SQS queue | [optional] 
**WithMetadata** | Pointer to **bool** | Include the originating S3 object&#39;s bucket and path in each record. | [optional] 

## Methods

### NewCrowdstrikeFdrSettingsConfig

`func NewCrowdstrikeFdrSettingsConfig(awsQueueUrl string, awsRegionName string, awsS3Url string, ) *CrowdstrikeFdrSettingsConfig`

NewCrowdstrikeFdrSettingsConfig instantiates a new CrowdstrikeFdrSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCrowdstrikeFdrSettingsConfigWithDefaults

`func NewCrowdstrikeFdrSettingsConfigWithDefaults() *CrowdstrikeFdrSettingsConfig`

NewCrowdstrikeFdrSettingsConfigWithDefaults instantiates a new CrowdstrikeFdrSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAwsQueueUrl

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsQueueUrl() string`

GetAwsQueueUrl returns the AwsQueueUrl field if non-nil, zero value otherwise.

### GetAwsQueueUrlOk

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsQueueUrlOk() (*string, bool)`

GetAwsQueueUrlOk returns a tuple with the AwsQueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsQueueUrl

`func (o *CrowdstrikeFdrSettingsConfig) SetAwsQueueUrl(v string)`

SetAwsQueueUrl sets AwsQueueUrl field to given value.


### GetAwsRegionName

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsRegionName() string`

GetAwsRegionName returns the AwsRegionName field if non-nil, zero value otherwise.

### GetAwsRegionNameOk

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsRegionNameOk() (*string, bool)`

GetAwsRegionNameOk returns a tuple with the AwsRegionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsRegionName

`func (o *CrowdstrikeFdrSettingsConfig) SetAwsRegionName(v string)`

SetAwsRegionName sets AwsRegionName field to given value.


### GetAwsS3Url

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsS3Url() string`

GetAwsS3Url returns the AwsS3Url field if non-nil, zero value otherwise.

### GetAwsS3UrlOk

`func (o *CrowdstrikeFdrSettingsConfig) GetAwsS3UrlOk() (*string, bool)`

GetAwsS3UrlOk returns a tuple with the AwsS3Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsS3Url

`func (o *CrowdstrikeFdrSettingsConfig) SetAwsS3Url(v string)`

SetAwsS3Url sets AwsS3Url field to given value.


### GetUseSyntheticData

`func (o *CrowdstrikeFdrSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *CrowdstrikeFdrSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *CrowdstrikeFdrSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *CrowdstrikeFdrSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetVisibilityTimeout

`func (o *CrowdstrikeFdrSettingsConfig) GetVisibilityTimeout() int32`

GetVisibilityTimeout returns the VisibilityTimeout field if non-nil, zero value otherwise.

### GetVisibilityTimeoutOk

`func (o *CrowdstrikeFdrSettingsConfig) GetVisibilityTimeoutOk() (*int32, bool)`

GetVisibilityTimeoutOk returns a tuple with the VisibilityTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTimeout

`func (o *CrowdstrikeFdrSettingsConfig) SetVisibilityTimeout(v int32)`

SetVisibilityTimeout sets VisibilityTimeout field to given value.

### HasVisibilityTimeout

`func (o *CrowdstrikeFdrSettingsConfig) HasVisibilityTimeout() bool`

HasVisibilityTimeout returns a boolean if a field has been set.

### GetWithMetadata

`func (o *CrowdstrikeFdrSettingsConfig) GetWithMetadata() bool`

GetWithMetadata returns the WithMetadata field if non-nil, zero value otherwise.

### GetWithMetadataOk

`func (o *CrowdstrikeFdrSettingsConfig) GetWithMetadataOk() (*bool, bool)`

GetWithMetadataOk returns a tuple with the WithMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithMetadata

`func (o *CrowdstrikeFdrSettingsConfig) SetWithMetadata(v bool)`

SetWithMetadata sets WithMetadata field to given value.

### HasWithMetadata

`func (o *CrowdstrikeFdrSettingsConfig) HasWithMetadata() bool`

HasWithMetadata returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


