# AnthropicProjectsSecretsConfig

Anthropic projects secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compliance_access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.anthropic_projects_secrets_config import AnthropicProjectsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicProjectsSecretsConfig from a JSON string
anthropic_projects_secrets_config_instance = AnthropicProjectsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicProjectsSecretsConfig.to_json())

# convert the object into a dict
anthropic_projects_secrets_config_dict = anthropic_projects_secrets_config_instance.to_dict()
# create an instance of AnthropicProjectsSecretsConfig from a dict
anthropic_projects_secrets_config_from_dict = AnthropicProjectsSecretsConfig.from_dict(anthropic_projects_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


