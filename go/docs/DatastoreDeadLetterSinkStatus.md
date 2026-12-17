# DatastoreDeadLetterSinkStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LastUpdatedAt** | Pointer to **string** |  | [optional] 
**LastWriteAt** | Pointer to **string** |  | [optional] 
**Status** | Pointer to [**ModelsPipelineStatusValue**](ModelsPipelineStatusValue.md) |  | [optional] 

## Methods

### NewDatastoreDeadLetterSinkStatus

`func NewDatastoreDeadLetterSinkStatus() *DatastoreDeadLetterSinkStatus`

NewDatastoreDeadLetterSinkStatus instantiates a new DatastoreDeadLetterSinkStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDatastoreDeadLetterSinkStatusWithDefaults

`func NewDatastoreDeadLetterSinkStatusWithDefaults() *DatastoreDeadLetterSinkStatus`

NewDatastoreDeadLetterSinkStatusWithDefaults instantiates a new DatastoreDeadLetterSinkStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLastUpdatedAt

`func (o *DatastoreDeadLetterSinkStatus) GetLastUpdatedAt() string`

GetLastUpdatedAt returns the LastUpdatedAt field if non-nil, zero value otherwise.

### GetLastUpdatedAtOk

`func (o *DatastoreDeadLetterSinkStatus) GetLastUpdatedAtOk() (*string, bool)`

GetLastUpdatedAtOk returns a tuple with the LastUpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdatedAt

`func (o *DatastoreDeadLetterSinkStatus) SetLastUpdatedAt(v string)`

SetLastUpdatedAt sets LastUpdatedAt field to given value.

### HasLastUpdatedAt

`func (o *DatastoreDeadLetterSinkStatus) HasLastUpdatedAt() bool`

HasLastUpdatedAt returns a boolean if a field has been set.

### GetLastWriteAt

`func (o *DatastoreDeadLetterSinkStatus) GetLastWriteAt() string`

GetLastWriteAt returns the LastWriteAt field if non-nil, zero value otherwise.

### GetLastWriteAtOk

`func (o *DatastoreDeadLetterSinkStatus) GetLastWriteAtOk() (*string, bool)`

GetLastWriteAtOk returns a tuple with the LastWriteAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastWriteAt

`func (o *DatastoreDeadLetterSinkStatus) SetLastWriteAt(v string)`

SetLastWriteAt sets LastWriteAt field to given value.

### HasLastWriteAt

`func (o *DatastoreDeadLetterSinkStatus) HasLastWriteAt() bool`

HasLastWriteAt returns a boolean if a field has been set.

### GetStatus

`func (o *DatastoreDeadLetterSinkStatus) GetStatus() ModelsPipelineStatusValue`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DatastoreDeadLetterSinkStatus) GetStatusOk() (*ModelsPipelineStatusValue, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DatastoreDeadLetterSinkStatus) SetStatus(v ModelsPipelineStatusValue)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *DatastoreDeadLetterSinkStatus) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


