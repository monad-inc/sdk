# ServicenowSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.servicenow_secrets_config import ServicenowSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ServicenowSecretsConfig from a JSON string
servicenow_secrets_config_instance = ServicenowSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(ServicenowSecretsConfig.to_json())

# convert the object into a dict
servicenow_secrets_config_dict = servicenow_secrets_config_instance.to_dict()
# create an instance of ServicenowSecretsConfig from a dict
servicenow_secrets_config_from_dict = ServicenowSecretsConfig.from_dict(servicenow_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


