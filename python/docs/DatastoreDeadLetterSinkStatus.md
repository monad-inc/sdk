# DatastoreDeadLetterSinkStatus

DeadLetterSink is set when the pipeline has a failure_settings sink.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_updated_at** | **str** |  | [optional] 
**last_write_at** | **str** |  | [optional] 
**status** | [**ModelsPipelineStatusValue**](ModelsPipelineStatusValue.md) |  | [optional] 

## Example

```python
from monad.models.datastore_dead_letter_sink_status import DatastoreDeadLetterSinkStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DatastoreDeadLetterSinkStatus from a JSON string
datastore_dead_letter_sink_status_instance = DatastoreDeadLetterSinkStatus.from_json(json)
# print the JSON string representation of the object
print(DatastoreDeadLetterSinkStatus.to_json())

# convert the object into a dict
datastore_dead_letter_sink_status_dict = datastore_dead_letter_sink_status_instance.to_dict()
# create an instance of DatastoreDeadLetterSinkStatus from a dict
datastore_dead_letter_sink_status_from_dict = DatastoreDeadLetterSinkStatus.from_dict(datastore_dead_letter_sink_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


