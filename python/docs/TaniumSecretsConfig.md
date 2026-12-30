# TaniumSecretsConfig

Tanium Endpoints secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.tanium_secrets_config import TaniumSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TaniumSecretsConfig from a JSON string
tanium_secrets_config_instance = TaniumSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(TaniumSecretsConfig.to_json())

# convert the object into a dict
tanium_secrets_config_dict = tanium_secrets_config_instance.to_dict()
# create an instance of TaniumSecretsConfig from a dict
tanium_secrets_config_from_dict = TaniumSecretsConfig.from_dict(tanium_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


