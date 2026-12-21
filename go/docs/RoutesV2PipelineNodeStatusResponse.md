# RoutesV2PipelineNodeStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvgBytesPerRecordEgress** | Pointer to **int32** |  | [optional] 
**AvgBytesPerRecordIngress** | Pointer to **int32** |  | [optional] 
**Backpressure** | Pointer to [**ModelsNodeBackpressure**](ModelsNodeBackpressure.md) |  | [optional] 
**ComponentType** | Pointer to **string** |  | [optional] 
**ComponentTypeId** | Pointer to **string** |  | [optional] 
**Egress** | Pointer to [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**Errors** | Pointer to **int32** |  | [optional] 
**Ingress** | Pointer to [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**LastIngestedTime** | Pointer to **string** |  | [optional] 
**LastRecordProcessedTime** | Pointer to **string** |  | [optional] 
**LastUpdatedAt** | Pointer to **string** |  | [optional] 
**NodeId** | Pointer to **string** |  | [optional] 
**NodeSlug** | Pointer to **string** |  | [optional] 
**Progress** | Pointer to [**ModelsProgressEntries**](ModelsProgressEntries.md) |  | [optional] 
**Status** | Pointer to [**ModelsPipelineStatusValue**](ModelsPipelineStatusValue.md) |  | [optional] 
**Warning** | Pointer to [**ModelsPipelineStatusWarning**](ModelsPipelineStatusWarning.md) |  | [optional] 

## Methods

### NewRoutesV2PipelineNodeStatusResponse

`func NewRoutesV2PipelineNodeStatusResponse() *RoutesV2PipelineNodeStatusResponse`

NewRoutesV2PipelineNodeStatusResponse instantiates a new RoutesV2PipelineNodeStatusResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRoutesV2PipelineNodeStatusResponseWithDefaults

`func NewRoutesV2PipelineNodeStatusResponseWithDefaults() *RoutesV2PipelineNodeStatusResponse`

NewRoutesV2PipelineNodeStatusResponseWithDefaults instantiates a new RoutesV2PipelineNodeStatusResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAvgBytesPerRecordEgress

`func (o *RoutesV2PipelineNodeStatusResponse) GetAvgBytesPerRecordEgress() int32`

GetAvgBytesPerRecordEgress returns the AvgBytesPerRecordEgress field if non-nil, zero value otherwise.

### GetAvgBytesPerRecordEgressOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetAvgBytesPerRecordEgressOk() (*int32, bool)`

GetAvgBytesPerRecordEgressOk returns a tuple with the AvgBytesPerRecordEgress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvgBytesPerRecordEgress

`func (o *RoutesV2PipelineNodeStatusResponse) SetAvgBytesPerRecordEgress(v int32)`

SetAvgBytesPerRecordEgress sets AvgBytesPerRecordEgress field to given value.

### HasAvgBytesPerRecordEgress

`func (o *RoutesV2PipelineNodeStatusResponse) HasAvgBytesPerRecordEgress() bool`

HasAvgBytesPerRecordEgress returns a boolean if a field has been set.

### GetAvgBytesPerRecordIngress

`func (o *RoutesV2PipelineNodeStatusResponse) GetAvgBytesPerRecordIngress() int32`

GetAvgBytesPerRecordIngress returns the AvgBytesPerRecordIngress field if non-nil, zero value otherwise.

### GetAvgBytesPerRecordIngressOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetAvgBytesPerRecordIngressOk() (*int32, bool)`

GetAvgBytesPerRecordIngressOk returns a tuple with the AvgBytesPerRecordIngress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvgBytesPerRecordIngress

`func (o *RoutesV2PipelineNodeStatusResponse) SetAvgBytesPerRecordIngress(v int32)`

SetAvgBytesPerRecordIngress sets AvgBytesPerRecordIngress field to given value.

### HasAvgBytesPerRecordIngress

`func (o *RoutesV2PipelineNodeStatusResponse) HasAvgBytesPerRecordIngress() bool`

HasAvgBytesPerRecordIngress returns a boolean if a field has been set.

### GetBackpressure

`func (o *RoutesV2PipelineNodeStatusResponse) GetBackpressure() ModelsNodeBackpressure`

GetBackpressure returns the Backpressure field if non-nil, zero value otherwise.

### GetBackpressureOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetBackpressureOk() (*ModelsNodeBackpressure, bool)`

GetBackpressureOk returns a tuple with the Backpressure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackpressure

`func (o *RoutesV2PipelineNodeStatusResponse) SetBackpressure(v ModelsNodeBackpressure)`

SetBackpressure sets Backpressure field to given value.

### HasBackpressure

`func (o *RoutesV2PipelineNodeStatusResponse) HasBackpressure() bool`

HasBackpressure returns a boolean if a field has been set.

### GetComponentType

`func (o *RoutesV2PipelineNodeStatusResponse) GetComponentType() string`

GetComponentType returns the ComponentType field if non-nil, zero value otherwise.

### GetComponentTypeOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetComponentTypeOk() (*string, bool)`

GetComponentTypeOk returns a tuple with the ComponentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentType

`func (o *RoutesV2PipelineNodeStatusResponse) SetComponentType(v string)`

SetComponentType sets ComponentType field to given value.

### HasComponentType

`func (o *RoutesV2PipelineNodeStatusResponse) HasComponentType() bool`

HasComponentType returns a boolean if a field has been set.

### GetComponentTypeId

`func (o *RoutesV2PipelineNodeStatusResponse) GetComponentTypeId() string`

GetComponentTypeId returns the ComponentTypeId field if non-nil, zero value otherwise.

### GetComponentTypeIdOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetComponentTypeIdOk() (*string, bool)`

GetComponentTypeIdOk returns a tuple with the ComponentTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentTypeId

`func (o *RoutesV2PipelineNodeStatusResponse) SetComponentTypeId(v string)`

SetComponentTypeId sets ComponentTypeId field to given value.

### HasComponentTypeId

`func (o *RoutesV2PipelineNodeStatusResponse) HasComponentTypeId() bool`

HasComponentTypeId returns a boolean if a field has been set.

### GetEgress

`func (o *RoutesV2PipelineNodeStatusResponse) GetEgress() ModelsDataUsage`

GetEgress returns the Egress field if non-nil, zero value otherwise.

### GetEgressOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetEgressOk() (*ModelsDataUsage, bool)`

GetEgressOk returns a tuple with the Egress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEgress

`func (o *RoutesV2PipelineNodeStatusResponse) SetEgress(v ModelsDataUsage)`

SetEgress sets Egress field to given value.

### HasEgress

`func (o *RoutesV2PipelineNodeStatusResponse) HasEgress() bool`

HasEgress returns a boolean if a field has been set.

### GetErrors

`func (o *RoutesV2PipelineNodeStatusResponse) GetErrors() int32`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetErrorsOk() (*int32, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *RoutesV2PipelineNodeStatusResponse) SetErrors(v int32)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *RoutesV2PipelineNodeStatusResponse) HasErrors() bool`

HasErrors returns a boolean if a field has been set.

### GetIngress

`func (o *RoutesV2PipelineNodeStatusResponse) GetIngress() ModelsDataUsage`

GetIngress returns the Ingress field if non-nil, zero value otherwise.

### GetIngressOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetIngressOk() (*ModelsDataUsage, bool)`

GetIngressOk returns a tuple with the Ingress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngress

`func (o *RoutesV2PipelineNodeStatusResponse) SetIngress(v ModelsDataUsage)`

SetIngress sets Ingress field to given value.

### HasIngress

`func (o *RoutesV2PipelineNodeStatusResponse) HasIngress() bool`

HasIngress returns a boolean if a field has been set.

### GetLastIngestedTime

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastIngestedTime() string`

GetLastIngestedTime returns the LastIngestedTime field if non-nil, zero value otherwise.

### GetLastIngestedTimeOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastIngestedTimeOk() (*string, bool)`

GetLastIngestedTimeOk returns a tuple with the LastIngestedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastIngestedTime

`func (o *RoutesV2PipelineNodeStatusResponse) SetLastIngestedTime(v string)`

SetLastIngestedTime sets LastIngestedTime field to given value.

### HasLastIngestedTime

`func (o *RoutesV2PipelineNodeStatusResponse) HasLastIngestedTime() bool`

HasLastIngestedTime returns a boolean if a field has been set.

### GetLastRecordProcessedTime

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastRecordProcessedTime() string`

GetLastRecordProcessedTime returns the LastRecordProcessedTime field if non-nil, zero value otherwise.

### GetLastRecordProcessedTimeOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastRecordProcessedTimeOk() (*string, bool)`

GetLastRecordProcessedTimeOk returns a tuple with the LastRecordProcessedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastRecordProcessedTime

`func (o *RoutesV2PipelineNodeStatusResponse) SetLastRecordProcessedTime(v string)`

SetLastRecordProcessedTime sets LastRecordProcessedTime field to given value.

### HasLastRecordProcessedTime

`func (o *RoutesV2PipelineNodeStatusResponse) HasLastRecordProcessedTime() bool`

HasLastRecordProcessedTime returns a boolean if a field has been set.

### GetLastUpdatedAt

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastUpdatedAt() string`

GetLastUpdatedAt returns the LastUpdatedAt field if non-nil, zero value otherwise.

### GetLastUpdatedAtOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetLastUpdatedAtOk() (*string, bool)`

GetLastUpdatedAtOk returns a tuple with the LastUpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdatedAt

`func (o *RoutesV2PipelineNodeStatusResponse) SetLastUpdatedAt(v string)`

SetLastUpdatedAt sets LastUpdatedAt field to given value.

### HasLastUpdatedAt

`func (o *RoutesV2PipelineNodeStatusResponse) HasLastUpdatedAt() bool`

HasLastUpdatedAt returns a boolean if a field has been set.

### GetNodeId

`func (o *RoutesV2PipelineNodeStatusResponse) GetNodeId() string`

GetNodeId returns the NodeId field if non-nil, zero value otherwise.

### GetNodeIdOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetNodeIdOk() (*string, bool)`

GetNodeIdOk returns a tuple with the NodeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodeId

`func (o *RoutesV2PipelineNodeStatusResponse) SetNodeId(v string)`

SetNodeId sets NodeId field to given value.

### HasNodeId

`func (o *RoutesV2PipelineNodeStatusResponse) HasNodeId() bool`

HasNodeId returns a boolean if a field has been set.

### GetNodeSlug

`func (o *RoutesV2PipelineNodeStatusResponse) GetNodeSlug() string`

GetNodeSlug returns the NodeSlug field if non-nil, zero value otherwise.

### GetNodeSlugOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetNodeSlugOk() (*string, bool)`

GetNodeSlugOk returns a tuple with the NodeSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodeSlug

`func (o *RoutesV2PipelineNodeStatusResponse) SetNodeSlug(v string)`

SetNodeSlug sets NodeSlug field to given value.

### HasNodeSlug

`func (o *RoutesV2PipelineNodeStatusResponse) HasNodeSlug() bool`

HasNodeSlug returns a boolean if a field has been set.

### GetProgress

`func (o *RoutesV2PipelineNodeStatusResponse) GetProgress() ModelsProgressEntries`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetProgressOk() (*ModelsProgressEntries, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *RoutesV2PipelineNodeStatusResponse) SetProgress(v ModelsProgressEntries)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *RoutesV2PipelineNodeStatusResponse) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetStatus

`func (o *RoutesV2PipelineNodeStatusResponse) GetStatus() ModelsPipelineStatusValue`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetStatusOk() (*ModelsPipelineStatusValue, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *RoutesV2PipelineNodeStatusResponse) SetStatus(v ModelsPipelineStatusValue)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *RoutesV2PipelineNodeStatusResponse) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetWarning

`func (o *RoutesV2PipelineNodeStatusResponse) GetWarning() ModelsPipelineStatusWarning`

GetWarning returns the Warning field if non-nil, zero value otherwise.

### GetWarningOk

`func (o *RoutesV2PipelineNodeStatusResponse) GetWarningOk() (*ModelsPipelineStatusWarning, bool)`

GetWarningOk returns a tuple with the Warning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarning

`func (o *RoutesV2PipelineNodeStatusResponse) SetWarning(v ModelsPipelineStatusWarning)`

SetWarning sets Warning field to given value.

### HasWarning

`func (o *RoutesV2PipelineNodeStatusResponse) HasWarning() bool`

HasWarning returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


