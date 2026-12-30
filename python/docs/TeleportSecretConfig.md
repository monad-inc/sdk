# TeleportSecretConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.teleport_secret_config import TeleportSecretConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TeleportSecretConfig from a JSON string
teleport_secret_config_instance = TeleportSecretConfig.from_json(json)
# print the JSON string representation of the object
print(TeleportSecretConfig.to_json())

# convert the object into a dict
teleport_secret_config_dict = teleport_secret_config_instance.to_dict()
# create an instance of TeleportSecretConfig from a dict
teleport_secret_config_from_dict = TeleportSecretConfig.from_dict(teleport_secret_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


