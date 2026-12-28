# ModelsPipelineEdgeStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bytes_filtered** | **int** |  | [optional] 
**bytes_passed** | **int** |  | [optional] 
**dead_letter_records_held** | **int** | DeadLetterRecordsHeld counts the dead letters held as of now, whatever the requested time range. Nil means unknown. A record can be counted twice if it was dead-lettered again after a failed publish. With a dead-letter sink, a small count can be records on their way to it. Records on shards draining after a scale-down are not counted. | [optional] 
**edge_id** | **str** |  | [optional] 
**records_dead_lettered** | **int** |  | [optional] 
**records_filtered** | **int** |  | [optional] 
**records_passed** | **int** |  | [optional] 

## Example

```python
from monad.models.models_pipeline_edge_status import ModelsPipelineEdgeStatus

# TODO update the JSON string below
json = "{}"
# create an instance of ModelsPipelineEdgeStatus from a JSON string
models_pipeline_edge_status_instance = ModelsPipelineEdgeStatus.from_json(json)
# print the JSON string representation of the object
print(ModelsPipelineEdgeStatus.to_json())

# convert the object into a dict
models_pipeline_edge_status_dict = models_pipeline_edge_status_instance.to_dict()
# create an instance of ModelsPipelineEdgeStatus from a dict
models_pipeline_edge_status_from_dict = ModelsPipelineEdgeStatus.from_dict(models_pipeline_edge_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


