# RoutesV2PipelineNodeStatusResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**avg_bytes_per_record_egress** | **int** |  | [optional] 
**avg_bytes_per_record_ingress** | **int** |  | [optional] 
**backpressure** | [**ModelsNodeBackpressure**](ModelsNodeBackpressure.md) |  | [optional] 
**component_type** | **str** |  | [optional] 
**component_type_id** | **str** |  | [optional] 
**egress** | [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**errors** | **int** |  | [optional] 
**ingress** | [**ModelsDataUsage**](ModelsDataUsage.md) |  | [optional] 
**last_ingested_time** | **str** |  | [optional] 
**last_record_processed_time** | **str** |  | [optional] 
**last_updated_at** | **str** |  | [optional] 
**node_id** | **str** |  | [optional] 
**node_slug** | **str** |  | [optional] 
**progress** | [**ModelsProgressEntries**](ModelsProgressEntries.md) |  | [optional] 
**status** | [**ModelsPipelineStatusValue**](ModelsPipelineStatusValue.md) |  | [optional] 
**warning** | [**ModelsPipelineStatusWarning**](ModelsPipelineStatusWarning.md) |  | [optional] 

## Example

```python
from monad.models.routes_v2_pipeline_node_status_response import RoutesV2PipelineNodeStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RoutesV2PipelineNodeStatusResponse from a JSON string
routes_v2_pipeline_node_status_response_instance = RoutesV2PipelineNodeStatusResponse.from_json(json)
# print the JSON string representation of the object
print(RoutesV2PipelineNodeStatusResponse.to_json())

# convert the object into a dict
routes_v2_pipeline_node_status_response_dict = routes_v2_pipeline_node_status_response_instance.to_dict()
# create an instance of RoutesV2PipelineNodeStatusResponse from a dict
routes_v2_pipeline_node_status_response_from_dict = RoutesV2PipelineNodeStatusResponse.from_dict(routes_v2_pipeline_node_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


