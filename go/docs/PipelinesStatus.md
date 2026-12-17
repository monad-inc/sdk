# PipelinesStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AverageSizeEgressed** | Pointer to **int32** |  | [optional] 
**AverageSizeIngested** | Pointer to **int32** |  | [optional] 
**DeadLetterSink** | Pointer to [**DatastoreDeadLetterSinkStatus**](DatastoreDeadLetterSinkStatus.md) |  | [optional] 
**Edges** | Pointer to [**[]ModelsPipelineEdgeStatus**](ModelsPipelineEdgeStatus.md) |  | [optional] 
**Egress** | Pointer to [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**Errors** | Pointer to **int32** |  | [optional] 
**Ingress** | Pointer to [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**LastIngestedTime** | Pointer to **string** |  | [optional] 
**LastUpdatedAt** | Pointer to **string** |  | [optional] 
**Nodes** | Pointer to [**[]ModelsPipelineNodeStatus**](ModelsPipelineNodeStatus.md) |  | [optional] 
**OrganizationId** | Pointer to **string** |  | [optional] 
**OrganizationName** | Pointer to **string** |  | [optional] 
**PipelineId** | Pointer to **string** |  | [optional] 
**PipelineName** | Pointer to **string** |  | [optional] 
**Progress** | Pointer to [**ModelsProgressEntries**](ModelsProgressEntries.md) |  | [optional] 
**Status** | Pointer to [**ModelsPipelineStatusValue**](ModelsPipelineStatusValue.md) |  | [optional] 
**Stream** | Pointer to [**ModelsPipelineStreamInfo**](ModelsPipelineStreamInfo.md) |  | [optional] 
**Warning** | Pointer to [**ModelsPipelineStatusWarning**](ModelsPipelineStatusWarning.md) |  | [optional] 

## Methods

### NewPipelinesStatus

`func NewPipelinesStatus() *PipelinesStatus`

NewPipelinesStatus instantiates a new PipelinesStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPipelinesStatusWithDefaults

`func NewPipelinesStatusWithDefaults() *PipelinesStatus`

NewPipelinesStatusWithDefaults instantiates a new PipelinesStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAverageSizeEgressed

`func (o *PipelinesStatus) GetAverageSizeEgressed() int32`

GetAverageSizeEgressed returns the AverageSizeEgressed field if non-nil, zero value otherwise.

### GetAverageSizeEgressedOk

`func (o *PipelinesStatus) GetAverageSizeEgressedOk() (*int32, bool)`

GetAverageSizeEgressedOk returns a tuple with the AverageSizeEgressed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAverageSizeEgressed

`func (o *PipelinesStatus) SetAverageSizeEgressed(v int32)`

SetAverageSizeEgressed sets AverageSizeEgressed field to given value.

### HasAverageSizeEgressed

`func (o *PipelinesStatus) HasAverageSizeEgressed() bool`

HasAverageSizeEgressed returns a boolean if a field has been set.

### GetAverageSizeIngested

`func (o *PipelinesStatus) GetAverageSizeIngested() int32`

GetAverageSizeIngested returns the AverageSizeIngested field if non-nil, zero value otherwise.

### GetAverageSizeIngestedOk

`func (o *PipelinesStatus) GetAverageSizeIngestedOk() (*int32, bool)`

GetAverageSizeIngestedOk returns a tuple with the AverageSizeIngested field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAverageSizeIngested

`func (o *PipelinesStatus) SetAverageSizeIngested(v int32)`

SetAverageSizeIngested sets AverageSizeIngested field to given value.

### HasAverageSizeIngested

`func (o *PipelinesStatus) HasAverageSizeIngested() bool`

HasAverageSizeIngested returns a boolean if a field has been set.

### GetDeadLetterSink

`func (o *PipelinesStatus) GetDeadLetterSink() DatastoreDeadLetterSinkStatus`

GetDeadLetterSink returns the DeadLetterSink field if non-nil, zero value otherwise.

### GetDeadLetterSinkOk

`func (o *PipelinesStatus) GetDeadLetterSinkOk() (*DatastoreDeadLetterSinkStatus, bool)`

GetDeadLetterSinkOk returns a tuple with the DeadLetterSink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeadLetterSink

`func (o *PipelinesStatus) SetDeadLetterSink(v DatastoreDeadLetterSinkStatus)`

SetDeadLetterSink sets DeadLetterSink field to given value.

### HasDeadLetterSink

`func (o *PipelinesStatus) HasDeadLetterSink() bool`

HasDeadLetterSink returns a boolean if a field has been set.

### GetEdges

`func (o *PipelinesStatus) GetEdges() []ModelsPipelineEdgeStatus`

GetEdges returns the Edges field if non-nil, zero value otherwise.

### GetEdgesOk

`func (o *PipelinesStatus) GetEdgesOk() (*[]ModelsPipelineEdgeStatus, bool)`

GetEdgesOk returns a tuple with the Edges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdges

`func (o *PipelinesStatus) SetEdges(v []ModelsPipelineEdgeStatus)`

SetEdges sets Edges field to given value.

### HasEdges

`func (o *PipelinesStatus) HasEdges() bool`

HasEdges returns a boolean if a field has been set.

### GetEgress

`func (o *PipelinesStatus) GetEgress() ModelsDataUsage`

GetEgress returns the Egress field if non-nil, zero value otherwise.

### GetEgressOk

`func (o *PipelinesStatus) GetEgressOk() (*ModelsDataUsage, bool)`

GetEgressOk returns a tuple with the Egress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEgress

`func (o *PipelinesStatus) SetEgress(v ModelsDataUsage)`

SetEgress sets Egress field to given value.

### HasEgress

`func (o *PipelinesStatus) HasEgress() bool`

HasEgress returns a boolean if a field has been set.

### GetErrors

`func (o *PipelinesStatus) GetErrors() int32`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *PipelinesStatus) GetErrorsOk() (*int32, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *PipelinesStatus) SetErrors(v int32)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *PipelinesStatus) HasErrors() bool`

HasErrors returns a boolean if a field has been set.

### GetIngress

`func (o *PipelinesStatus) GetIngress() ModelsDataUsage`

GetIngress returns the Ingress field if non-nil, zero value otherwise.

### GetIngressOk

`func (o *PipelinesStatus) GetIngressOk() (*ModelsDataUsage, bool)`

GetIngressOk returns a tuple with the Ingress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngress

`func (o *PipelinesStatus) SetIngress(v ModelsDataUsage)`

SetIngress sets Ingress field to given value.

### HasIngress

`func (o *PipelinesStatus) HasIngress() bool`

HasIngress returns a boolean if a field has been set.

### GetLastIngestedTime

`func (o *PipelinesStatus) GetLastIngestedTime() string`

GetLastIngestedTime returns the LastIngestedTime field if non-nil, zero value otherwise.

### GetLastIngestedTimeOk

`func (o *PipelinesStatus) GetLastIngestedTimeOk() (*string, bool)`

GetLastIngestedTimeOk returns a tuple with the LastIngestedTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastIngestedTime

`func (o *PipelinesStatus) SetLastIngestedTime(v string)`

SetLastIngestedTime sets LastIngestedTime field to given value.

### HasLastIngestedTime

`func (o *PipelinesStatus) HasLastIngestedTime() bool`

HasLastIngestedTime returns a boolean if a field has been set.

### GetLastUpdatedAt

`func (o *PipelinesStatus) GetLastUpdatedAt() string`

GetLastUpdatedAt returns the LastUpdatedAt field if non-nil, zero value otherwise.

### GetLastUpdatedAtOk

`func (o *PipelinesStatus) GetLastUpdatedAtOk() (*string, bool)`

GetLastUpdatedAtOk returns a tuple with the LastUpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdatedAt

`func (o *PipelinesStatus) SetLastUpdatedAt(v string)`

SetLastUpdatedAt sets LastUpdatedAt field to given value.

### HasLastUpdatedAt

`func (o *PipelinesStatus) HasLastUpdatedAt() bool`

HasLastUpdatedAt returns a boolean if a field has been set.

### GetNodes

`func (o *PipelinesStatus) GetNodes() []ModelsPipelineNodeStatus`

GetNodes returns the Nodes field if non-nil, zero value otherwise.

### GetNodesOk

`func (o *PipelinesStatus) GetNodesOk() (*[]ModelsPipelineNodeStatus, bool)`

GetNodesOk returns a tuple with the Nodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodes

`func (o *PipelinesStatus) SetNodes(v []ModelsPipelineNodeStatus)`

SetNodes sets Nodes field to given value.

### HasNodes

`func (o *PipelinesStatus) HasNodes() bool`

HasNodes returns a boolean if a field has been set.

### GetOrganizationId

`func (o *PipelinesStatus) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *PipelinesStatus) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *PipelinesStatus) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.

### HasOrganizationId

`func (o *PipelinesStatus) HasOrganizationId() bool`

HasOrganizationId returns a boolean if a field has been set.

### GetOrganizationName

`func (o *PipelinesStatus) GetOrganizationName() string`

GetOrganizationName returns the OrganizationName field if non-nil, zero value otherwise.

### GetOrganizationNameOk

`func (o *PipelinesStatus) GetOrganizationNameOk() (*string, bool)`

GetOrganizationNameOk returns a tuple with the OrganizationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationName

`func (o *PipelinesStatus) SetOrganizationName(v string)`

SetOrganizationName sets OrganizationName field to given value.

### HasOrganizationName

`func (o *PipelinesStatus) HasOrganizationName() bool`

HasOrganizationName returns a boolean if a field has been set.

### GetPipelineId

`func (o *PipelinesStatus) GetPipelineId() string`

GetPipelineId returns the PipelineId field if non-nil, zero value otherwise.

### GetPipelineIdOk

`func (o *PipelinesStatus) GetPipelineIdOk() (*string, bool)`

GetPipelineIdOk returns a tuple with the PipelineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPipelineId

`func (o *PipelinesStatus) SetPipelineId(v string)`

SetPipelineId sets PipelineId field to given value.

### HasPipelineId

`func (o *PipelinesStatus) HasPipelineId() bool`

HasPipelineId returns a boolean if a field has been set.

### GetPipelineName

`func (o *PipelinesStatus) GetPipelineName() string`

GetPipelineName returns the PipelineName field if non-nil, zero value otherwise.

### GetPipelineNameOk

`func (o *PipelinesStatus) GetPipelineNameOk() (*string, bool)`

GetPipelineNameOk returns a tuple with the PipelineName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPipelineName

`func (o *PipelinesStatus) SetPipelineName(v string)`

SetPipelineName sets PipelineName field to given value.

### HasPipelineName

`func (o *PipelinesStatus) HasPipelineName() bool`

HasPipelineName returns a boolean if a field has been set.

### GetProgress

`func (o *PipelinesStatus) GetProgress() ModelsProgressEntries`

GetProgress returns the Progress field if non-nil, zero value otherwise.

### GetProgressOk

`func (o *PipelinesStatus) GetProgressOk() (*ModelsProgressEntries, bool)`

GetProgressOk returns a tuple with the Progress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProgress

`func (o *PipelinesStatus) SetProgress(v ModelsProgressEntries)`

SetProgress sets Progress field to given value.

### HasProgress

`func (o *PipelinesStatus) HasProgress() bool`

HasProgress returns a boolean if a field has been set.

### GetStatus

`func (o *PipelinesStatus) GetStatus() ModelsPipelineStatusValue`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PipelinesStatus) GetStatusOk() (*ModelsPipelineStatusValue, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PipelinesStatus) SetStatus(v ModelsPipelineStatusValue)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PipelinesStatus) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetStream

`func (o *PipelinesStatus) GetStream() ModelsPipelineStreamInfo`

GetStream returns the Stream field if non-nil, zero value otherwise.

### GetStreamOk

`func (o *PipelinesStatus) GetStreamOk() (*ModelsPipelineStreamInfo, bool)`

GetStreamOk returns a tuple with the Stream field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStream

`func (o *PipelinesStatus) SetStream(v ModelsPipelineStreamInfo)`

SetStream sets Stream field to given value.

### HasStream

`func (o *PipelinesStatus) HasStream() bool`

HasStream returns a boolean if a field has been set.

### GetWarning

`func (o *PipelinesStatus) GetWarning() ModelsPipelineStatusWarning`

GetWarning returns the Warning field if non-nil, zero value otherwise.

### GetWarningOk

`func (o *PipelinesStatus) GetWarningOk() (*ModelsPipelineStatusWarning, bool)`

GetWarningOk returns a tuple with the Warning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarning

`func (o *PipelinesStatus) SetWarning(v ModelsPipelineStatusWarning)`

SetWarning sets Warning field to given value.

### HasWarning

`func (o *PipelinesStatus) HasWarning() bool`

HasWarning returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


