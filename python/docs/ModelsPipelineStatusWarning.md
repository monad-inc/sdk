# ModelsPipelineStatusWarning

Warning is set when the metrics could not be loaded and the status holds only the database fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**metrics** | **List[str]** |  | [optional] 

## Example

```python
from monad.models.models_pipeline_status_warning import ModelsPipelineStatusWarning

# TODO update the JSON string below
json = "{}"
# create an instance of ModelsPipelineStatusWarning from a JSON string
models_pipeline_status_warning_instance = ModelsPipelineStatusWarning.from_json(json)
# print the JSON string representation of the object
print(ModelsPipelineStatusWarning.to_json())

# convert the object into a dict
models_pipeline_status_warning_dict = models_pipeline_status_warning_instance.to_dict()
# create an instance of ModelsPipelineStatusWarning from a dict
models_pipeline_status_warning_from_dict = ModelsPipelineStatusWarning.from_dict(models_pipeline_status_warning_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


