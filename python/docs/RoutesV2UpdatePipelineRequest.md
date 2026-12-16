# RoutesV2UpdatePipelineRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**edges** | [**List[RoutesV2PipelineRequestEdge]**](RoutesV2PipelineRequestEdge.md) |  | [optional] 
**enabled** | **bool** |  | [optional] 
**failure_settings** | **object** | FailureSettings: omitted leaves them unchanged; null clears them. Requires the dead_letters feature unless null. | [optional] 
**name** | **str** |  | [optional] 
**nodes** | [**List[RoutesV2PipelineRequestNode]**](RoutesV2PipelineRequestNode.md) |  | [optional] 
**tags** | **List[str]** | Tags: nil leaves tags unchanged; a set replaces them; [] clears them. | [optional] 

## Example

```python
from monad.models.routes_v2_update_pipeline_request import RoutesV2UpdatePipelineRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RoutesV2UpdatePipelineRequest from a JSON string
routes_v2_update_pipeline_request_instance = RoutesV2UpdatePipelineRequest.from_json(json)
# print the JSON string representation of the object
print(RoutesV2UpdatePipelineRequest.to_json())

# convert the object into a dict
routes_v2_update_pipeline_request_dict = routes_v2_update_pipeline_request_instance.to_dict()
# create an instance of RoutesV2UpdatePipelineRequest from a dict
routes_v2_update_pipeline_request_from_dict = RoutesV2UpdatePipelineRequest.from_dict(routes_v2_update_pipeline_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


