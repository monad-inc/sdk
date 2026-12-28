# ModelsPipelineEdgeStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BytesFiltered** | Pointer to **int32** |  | [optional] 
**BytesPassed** | Pointer to **int32** |  | [optional] 
**DeadLetterRecordsHeld** | Pointer to **int32** | DeadLetterRecordsHeld counts the dead letters held as of now, whatever the requested time range. Nil means unknown. A record can be counted twice if it was dead-lettered again after a failed publish. With a dead-letter sink, a small count can be records on their way to it. Records on shards draining after a scale-down are not counted. | [optional] 
**EdgeId** | Pointer to **string** |  | [optional] 
**RecordsDeadLettered** | Pointer to **int32** |  | [optional] 
**RecordsFiltered** | Pointer to **int32** |  | [optional] 
**RecordsPassed** | Pointer to **int32** |  | [optional] 

## Methods

### NewModelsPipelineEdgeStatus

`func NewModelsPipelineEdgeStatus() *ModelsPipelineEdgeStatus`

NewModelsPipelineEdgeStatus instantiates a new ModelsPipelineEdgeStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewModelsPipelineEdgeStatusWithDefaults

`func NewModelsPipelineEdgeStatusWithDefaults() *ModelsPipelineEdgeStatus`

NewModelsPipelineEdgeStatusWithDefaults instantiates a new ModelsPipelineEdgeStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBytesFiltered

`func (o *ModelsPipelineEdgeStatus) GetBytesFiltered() int32`

GetBytesFiltered returns the BytesFiltered field if non-nil, zero value otherwise.

### GetBytesFilteredOk

`func (o *ModelsPipelineEdgeStatus) GetBytesFilteredOk() (*int32, bool)`

GetBytesFilteredOk returns a tuple with the BytesFiltered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesFiltered

`func (o *ModelsPipelineEdgeStatus) SetBytesFiltered(v int32)`

SetBytesFiltered sets BytesFiltered field to given value.

### HasBytesFiltered

`func (o *ModelsPipelineEdgeStatus) HasBytesFiltered() bool`

HasBytesFiltered returns a boolean if a field has been set.

### GetBytesPassed

`func (o *ModelsPipelineEdgeStatus) GetBytesPassed() int32`

GetBytesPassed returns the BytesPassed field if non-nil, zero value otherwise.

### GetBytesPassedOk

`func (o *ModelsPipelineEdgeStatus) GetBytesPassedOk() (*int32, bool)`

GetBytesPassedOk returns a tuple with the BytesPassed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBytesPassed

`func (o *ModelsPipelineEdgeStatus) SetBytesPassed(v int32)`

SetBytesPassed sets BytesPassed field to given value.

### HasBytesPassed

`func (o *ModelsPipelineEdgeStatus) HasBytesPassed() bool`

HasBytesPassed returns a boolean if a field has been set.

### GetDeadLetterRecordsHeld

`func (o *ModelsPipelineEdgeStatus) GetDeadLetterRecordsHeld() int32`

GetDeadLetterRecordsHeld returns the DeadLetterRecordsHeld field if non-nil, zero value otherwise.

### GetDeadLetterRecordsHeldOk

`func (o *ModelsPipelineEdgeStatus) GetDeadLetterRecordsHeldOk() (*int32, bool)`

GetDeadLetterRecordsHeldOk returns a tuple with the DeadLetterRecordsHeld field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeadLetterRecordsHeld

`func (o *ModelsPipelineEdgeStatus) SetDeadLetterRecordsHeld(v int32)`

SetDeadLetterRecordsHeld sets DeadLetterRecordsHeld field to given value.

### HasDeadLetterRecordsHeld

`func (o *ModelsPipelineEdgeStatus) HasDeadLetterRecordsHeld() bool`

HasDeadLetterRecordsHeld returns a boolean if a field has been set.

### GetEdgeId

`func (o *ModelsPipelineEdgeStatus) GetEdgeId() string`

GetEdgeId returns the EdgeId field if non-nil, zero value otherwise.

### GetEdgeIdOk

`func (o *ModelsPipelineEdgeStatus) GetEdgeIdOk() (*string, bool)`

GetEdgeIdOk returns a tuple with the EdgeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEdgeId

`func (o *ModelsPipelineEdgeStatus) SetEdgeId(v string)`

SetEdgeId sets EdgeId field to given value.

### HasEdgeId

`func (o *ModelsPipelineEdgeStatus) HasEdgeId() bool`

HasEdgeId returns a boolean if a field has been set.

### GetRecordsDeadLettered

`func (o *ModelsPipelineEdgeStatus) GetRecordsDeadLettered() int32`

GetRecordsDeadLettered returns the RecordsDeadLettered field if non-nil, zero value otherwise.

### GetRecordsDeadLetteredOk

`func (o *ModelsPipelineEdgeStatus) GetRecordsDeadLetteredOk() (*int32, bool)`

GetRecordsDeadLetteredOk returns a tuple with the RecordsDeadLettered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordsDeadLettered

`func (o *ModelsPipelineEdgeStatus) SetRecordsDeadLettered(v int32)`

SetRecordsDeadLettered sets RecordsDeadLettered field to given value.

### HasRecordsDeadLettered

`func (o *ModelsPipelineEdgeStatus) HasRecordsDeadLettered() bool`

HasRecordsDeadLettered returns a boolean if a field has been set.

### GetRecordsFiltered

`func (o *ModelsPipelineEdgeStatus) GetRecordsFiltered() int32`

GetRecordsFiltered returns the RecordsFiltered field if non-nil, zero value otherwise.

### GetRecordsFilteredOk

`func (o *ModelsPipelineEdgeStatus) GetRecordsFilteredOk() (*int32, bool)`

GetRecordsFilteredOk returns a tuple with the RecordsFiltered field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordsFiltered

`func (o *ModelsPipelineEdgeStatus) SetRecordsFiltered(v int32)`

SetRecordsFiltered sets RecordsFiltered field to given value.

### HasRecordsFiltered

`func (o *ModelsPipelineEdgeStatus) HasRecordsFiltered() bool`

HasRecordsFiltered returns a boolean if a field has been set.

### GetRecordsPassed

`func (o *ModelsPipelineEdgeStatus) GetRecordsPassed() int32`

GetRecordsPassed returns the RecordsPassed field if non-nil, zero value otherwise.

### GetRecordsPassedOk

`func (o *ModelsPipelineEdgeStatus) GetRecordsPassedOk() (*int32, bool)`

GetRecordsPassedOk returns a tuple with the RecordsPassed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordsPassed

`func (o *ModelsPipelineEdgeStatus) SetRecordsPassed(v int32)`

SetRecordsPassed sets RecordsPassed field to given value.

### HasRecordsPassed

`func (o *ModelsPipelineEdgeStatus) HasRecordsPassed() bool`

HasRecordsPassed returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


