# OpenaiComplianceLogsSourceConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Organization** | Pointer to [**OpenaiComplianceLogsSourceOrganization**](OpenaiComplianceLogsSourceOrganization.md) |  | [optional] 
**SourceType** | **string** |  | 
**Workspace** | Pointer to [**OpenaiComplianceLogsSourceWorkspace**](OpenaiComplianceLogsSourceWorkspace.md) |  | [optional] 

## Methods

### NewOpenaiComplianceLogsSourceConfig

`func NewOpenaiComplianceLogsSourceConfig(sourceType string, ) *OpenaiComplianceLogsSourceConfig`

NewOpenaiComplianceLogsSourceConfig instantiates a new OpenaiComplianceLogsSourceConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOpenaiComplianceLogsSourceConfigWithDefaults

`func NewOpenaiComplianceLogsSourceConfigWithDefaults() *OpenaiComplianceLogsSourceConfig`

NewOpenaiComplianceLogsSourceConfigWithDefaults instantiates a new OpenaiComplianceLogsSourceConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrganization

`func (o *OpenaiComplianceLogsSourceConfig) GetOrganization() OpenaiComplianceLogsSourceOrganization`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *OpenaiComplianceLogsSourceConfig) GetOrganizationOk() (*OpenaiComplianceLogsSourceOrganization, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *OpenaiComplianceLogsSourceConfig) SetOrganization(v OpenaiComplianceLogsSourceOrganization)`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *OpenaiComplianceLogsSourceConfig) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### GetSourceType

`func (o *OpenaiComplianceLogsSourceConfig) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *OpenaiComplianceLogsSourceConfig) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *OpenaiComplianceLogsSourceConfig) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.


### GetWorkspace

`func (o *OpenaiComplianceLogsSourceConfig) GetWorkspace() OpenaiComplianceLogsSourceWorkspace`

GetWorkspace returns the Workspace field if non-nil, zero value otherwise.

### GetWorkspaceOk

`func (o *OpenaiComplianceLogsSourceConfig) GetWorkspaceOk() (*OpenaiComplianceLogsSourceWorkspace, bool)`

GetWorkspaceOk returns a tuple with the Workspace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspace

`func (o *OpenaiComplianceLogsSourceConfig) SetWorkspace(v OpenaiComplianceLogsSourceWorkspace)`

SetWorkspace sets Workspace field to given value.

### HasWorkspace

`func (o *OpenaiComplianceLogsSourceConfig) HasWorkspace() bool`

HasWorkspace returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


