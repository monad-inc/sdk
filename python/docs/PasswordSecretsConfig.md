# PasswordSecretsConfig

1password Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bearer_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.password_secrets_config import PasswordSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PasswordSecretsConfig from a JSON string
password_secrets_config_instance = PasswordSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(PasswordSecretsConfig.to_json())

# convert the object into a dict
password_secrets_config_dict = password_secrets_config_instance.to_dict()
# create an instance of PasswordSecretsConfig from a dict
password_secrets_config_from_dict = PasswordSecretsConfig.from_dict(password_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


