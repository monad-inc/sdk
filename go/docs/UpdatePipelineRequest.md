# UpdatePipelineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** |  | [optional] 
**Edges** | Pointer to [**[]RoutesV2PipelineRequestEdge**](RoutesV2PipelineRequestEdge.md) |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**FailureSettings** | Pointer to **map[string]interface{}** | FailureSettings: omitted leaves them unchanged; null clears them. Requires the dead_letters feature unless null. | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Nodes** | Pointer to [**[]RoutesV2PipelineRequestNode**](RoutesV2PipelineRequestNode.md) |  | [optional] 
**Tags** | Pointer to **[]string** | Tags: nil leaves tags unchanged; a set replaces them; [] clears them. | [optional] 

## Methods

### NewUpdatePipelineRequest

`func NewUpdatePipelineRequest() *UpdatePipelineRequest`

NewUpdatePipelineRequest instantiates a new UpdatePipelineRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdatePipelineRequestWithDefaults

`func NewUpdatePipelineRequestWithDefaults() *UpdatePipelineRequest`

NewUpdatePipelineRequestWithDefaults instantiates a new UpdatePipelineRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *UpdatePipelineRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdatePipelineRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdatePipelineRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdatePipelineRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEdges

`func (o *UpdatePipelineRequest) GetEdges() []RoutesV2PipelineRequestEdge`

GetEdges returns the Edges field if non-nil, zero value otherwise.

### GetEdgesOk

`func (o *UpdatePipelineRequest) GetEdgesOk() (*[]RoutesV2PipelineRequestEdge, bool)`

GetEdgesOk returns a tuple with the Edges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdges

`func (o *UpdatePipelineRequest) SetEdges(v []RoutesV2PipelineRequestEdge)`

SetEdges sets Edges field to given value.

### HasEdges

`func (o *UpdatePipelineRequest) HasEdges() bool`

HasEdges returns a boolean if a field has been set.

### GetEnabled

`func (o *UpdatePipelineRequest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UpdatePipelineRequest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UpdatePipelineRequest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *UpdatePipelineRequest) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetFailureSettings

`func (o *UpdatePipelineRequest) GetFailureSettings() map[string]interface{}`

GetFailureSettings returns the FailureSettings field if non-nil, zero value otherwise.

### GetFailureSettingsOk

`func (o *UpdatePipelineRequest) GetFailureSettingsOk() (*map[string]interface{}, bool)`

GetFailureSettingsOk returns a tuple with the FailureSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureSettings

`func (o *UpdatePipelineRequest) SetFailureSettings(v map[string]interface{})`

SetFailureSettings sets FailureSettings field to given value.

### HasFailureSettings

`func (o *UpdatePipelineRequest) HasFailureSettings() bool`

HasFailureSettings returns a boolean if a field has been set.

### GetName

`func (o *UpdatePipelineRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdatePipelineRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdatePipelineRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdatePipelineRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNodes

`func (o *UpdatePipelineRequest) GetNodes() []RoutesV2PipelineRequestNode`

GetNodes returns the Nodes field if non-nil, zero value otherwise.

### GetNodesOk

`func (o *UpdatePipelineRequest) GetNodesOk() (*[]RoutesV2PipelineRequestNode, bool)`

GetNodesOk returns a tuple with the Nodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodes

`func (o *UpdatePipelineRequest) SetNodes(v []RoutesV2PipelineRequestNode)`

SetNodes sets Nodes field to given value.

### HasNodes

`func (o *UpdatePipelineRequest) HasNodes() bool`

HasNodes returns a boolean if a field has been set.

### GetTags

`func (o *UpdatePipelineRequest) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdatePipelineRequest) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdatePipelineRequest) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *UpdatePipelineRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


