# ZoomSecretsConfig

Zoom secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.zoom_secrets_config import ZoomSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ZoomSecretsConfig from a JSON string
zoom_secrets_config_instance = ZoomSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(ZoomSecretsConfig.to_json())

# convert the object into a dict
zoom_secrets_config_dict = zoom_secrets_config_instance.to_dict()
# create an instance of ZoomSecretsConfig from a dict
zoom_secrets_config_from_dict = ZoomSecretsConfig.from_dict(zoom_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


