# AikidoActivityLogSecretsConfig

Aikido Activity Log secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.aikido_activity_log_secrets_config import AikidoActivityLogSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoActivityLogSecretsConfig from a JSON string
aikido_activity_log_secrets_config_instance = AikidoActivityLogSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoActivityLogSecretsConfig.to_json())

# convert the object into a dict
aikido_activity_log_secrets_config_dict = aikido_activity_log_secrets_config_instance.to_dict()
# create an instance of AikidoActivityLogSecretsConfig from a dict
aikido_activity_log_secrets_config_from_dict = AikidoActivityLogSecretsConfig.from_dict(aikido_activity_log_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


