# MlflowGenaiTracesSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.mlflow_genai_traces_settings import MlflowGenaiTracesSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MlflowGenaiTracesSettings from a JSON string
mlflow_genai_traces_settings_instance = MlflowGenaiTracesSettings.from_json(json)
# print the JSON string representation of the object
print(MlflowGenaiTracesSettings.to_json())

# convert the object into a dict
mlflow_genai_traces_settings_dict = mlflow_genai_traces_settings_instance.to_dict()
# create an instance of MlflowGenaiTracesSettings from a dict
mlflow_genai_traces_settings_from_dict = MlflowGenaiTracesSettings.from_dict(mlflow_genai_traces_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


