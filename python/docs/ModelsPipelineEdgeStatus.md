# ModelsPipelineEdgeStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bytes_filtered** | **int** |  | [optional] 
**bytes_passed** | **int** |  | [optional] 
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


