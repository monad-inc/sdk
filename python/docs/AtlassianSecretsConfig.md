# AtlassianSecretsConfig

Atlassian secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.atlassian_secrets_config import AtlassianSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AtlassianSecretsConfig from a JSON string
atlassian_secrets_config_instance = AtlassianSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AtlassianSecretsConfig.to_json())

# convert the object into a dict
atlassian_secrets_config_dict = atlassian_secrets_config_instance.to_dict()
# create an instance of AtlassianSecretsConfig from a dict
atlassian_secrets_config_from_dict = AtlassianSecretsConfig.from_dict(atlassian_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


