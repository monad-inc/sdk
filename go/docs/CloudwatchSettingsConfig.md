# CloudwatchSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**IngestionLagSeconds** | Pointer to **int32** | Hold-back window in seconds. Events whose producer timestamp is newer than (now - IngestionLagSeconds) are skipped this poll and emitted on a later one, once CloudWatch has had time to ingest any late-arriving peers at that timestamp. Sets a lower bound on end-to-end latency but eliminates cursor-jump data loss on late arrivals within the window. See the \&quot;Lag Time\&quot; section of the input&#39;s docs for how to size this. | [optional] 
**LogGroupNamePrefix** | Pointer to **string** | Value to filter log groups whose name starts with the provided prefix. | [optional] 
**Region** | **string** | The AWS region where Cloudwatch is enabled. | 
**RoleArn** | Pointer to **string** | The ARN of the IAM role to assume for accessing Cloudwatch. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewCloudwatchSettingsConfig

`func NewCloudwatchSettingsConfig(region string, ) *CloudwatchSettingsConfig`

NewCloudwatchSettingsConfig instantiates a new CloudwatchSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCloudwatchSettingsConfigWithDefaults

`func NewCloudwatchSettingsConfigWithDefaults() *CloudwatchSettingsConfig`

NewCloudwatchSettingsConfigWithDefaults instantiates a new CloudwatchSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *CloudwatchSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *CloudwatchSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *CloudwatchSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *CloudwatchSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetIngestionLagSeconds

`func (o *CloudwatchSettingsConfig) GetIngestionLagSeconds() int32`

GetIngestionLagSeconds returns the IngestionLagSeconds field if non-nil, zero value otherwise.

### GetIngestionLagSecondsOk

`func (o *CloudwatchSettingsConfig) GetIngestionLagSecondsOk() (*int32, bool)`

GetIngestionLagSecondsOk returns a tuple with the IngestionLagSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionLagSeconds

`func (o *CloudwatchSettingsConfig) SetIngestionLagSeconds(v int32)`

SetIngestionLagSeconds sets IngestionLagSeconds field to given value.

### HasIngestionLagSeconds

`func (o *CloudwatchSettingsConfig) HasIngestionLagSeconds() bool`

HasIngestionLagSeconds returns a boolean if a field has been set.

### GetLogGroupNamePrefix

`func (o *CloudwatchSettingsConfig) GetLogGroupNamePrefix() string`

GetLogGroupNamePrefix returns the LogGroupNamePrefix field if non-nil, zero value otherwise.

### GetLogGroupNamePrefixOk

`func (o *CloudwatchSettingsConfig) GetLogGroupNamePrefixOk() (*string, bool)`

GetLogGroupNamePrefixOk returns a tuple with the LogGroupNamePrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupNamePrefix

`func (o *CloudwatchSettingsConfig) SetLogGroupNamePrefix(v string)`

SetLogGroupNamePrefix sets LogGroupNamePrefix field to given value.

### HasLogGroupNamePrefix

`func (o *CloudwatchSettingsConfig) HasLogGroupNamePrefix() bool`

HasLogGroupNamePrefix returns a boolean if a field has been set.

### GetRegion

`func (o *CloudwatchSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *CloudwatchSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *CloudwatchSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetRoleArn

`func (o *CloudwatchSettingsConfig) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *CloudwatchSettingsConfig) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *CloudwatchSettingsConfig) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *CloudwatchSettingsConfig) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *CloudwatchSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *CloudwatchSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *CloudwatchSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *CloudwatchSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


