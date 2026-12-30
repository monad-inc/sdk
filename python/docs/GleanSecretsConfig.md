# GleanSecretsConfig

Glean Insights secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.glean_secrets_config import GleanSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GleanSecretsConfig from a JSON string
glean_secrets_config_instance = GleanSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(GleanSecretsConfig.to_json())

# convert the object into a dict
glean_secrets_config_dict = glean_secrets_config_instance.to_dict()
# create an instance of GleanSecretsConfig from a dict
glean_secrets_config_from_dict = GleanSecretsConfig.from_dict(glean_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


