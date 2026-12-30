# Rapid7SecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.rapid7_secrets_config import Rapid7SecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of Rapid7SecretsConfig from a JSON string
rapid7_secrets_config_instance = Rapid7SecretsConfig.from_json(json)
# print the JSON string representation of the object
print(Rapid7SecretsConfig.to_json())

# convert the object into a dict
rapid7_secrets_config_dict = rapid7_secrets_config_instance.to_dict()
# create an instance of Rapid7SecretsConfig from a dict
rapid7_secrets_config_from_dict = Rapid7SecretsConfig.from_dict(rapid7_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


