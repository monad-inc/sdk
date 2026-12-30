# RdsAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, fetches from the beginning of available logs. | [optional] 
**DbInstanceIdentifier** | **string** | Identifier of a specific RDS DB instance to scope ingestion. | 
**Region** | **string** | The AWS region where the RDS instances are deployed. | 
**RoleArn** | Pointer to **string** | The ARN of the IAM role to assume for accessing RDS and CloudWatch Logs. | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewRdsAuditLogsSettingsConfig

`func NewRdsAuditLogsSettingsConfig(dbInstanceIdentifier string, region string, ) *RdsAuditLogsSettingsConfig`

NewRdsAuditLogsSettingsConfig instantiates a new RdsAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRdsAuditLogsSettingsConfigWithDefaults

`func NewRdsAuditLogsSettingsConfigWithDefaults() *RdsAuditLogsSettingsConfig`

NewRdsAuditLogsSettingsConfigWithDefaults instantiates a new RdsAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *RdsAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *RdsAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *RdsAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *RdsAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetDbInstanceIdentifier

`func (o *RdsAuditLogsSettingsConfig) GetDbInstanceIdentifier() string`

GetDbInstanceIdentifier returns the DbInstanceIdentifier field if non-nil, zero value otherwise.

### GetDbInstanceIdentifierOk

`func (o *RdsAuditLogsSettingsConfig) GetDbInstanceIdentifierOk() (*string, bool)`

GetDbInstanceIdentifierOk returns a tuple with the DbInstanceIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbInstanceIdentifier

`func (o *RdsAuditLogsSettingsConfig) SetDbInstanceIdentifier(v string)`

SetDbInstanceIdentifier sets DbInstanceIdentifier field to given value.


### GetRegion

`func (o *RdsAuditLogsSettingsConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *RdsAuditLogsSettingsConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *RdsAuditLogsSettingsConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetRoleArn

`func (o *RdsAuditLogsSettingsConfig) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *RdsAuditLogsSettingsConfig) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *RdsAuditLogsSettingsConfig) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *RdsAuditLogsSettingsConfig) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *RdsAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *RdsAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *RdsAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *RdsAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


