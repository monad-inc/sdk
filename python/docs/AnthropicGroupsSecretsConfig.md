# AnthropicGroupsSecretsConfig

Anthropic groups secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compliance_access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.anthropic_groups_secrets_config import AnthropicGroupsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicGroupsSecretsConfig from a JSON string
anthropic_groups_secrets_config_instance = AnthropicGroupsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicGroupsSecretsConfig.to_json())

# convert the object into a dict
anthropic_groups_secrets_config_dict = anthropic_groups_secrets_config_instance.to_dict()
# create an instance of AnthropicGroupsSecretsConfig from a dict
anthropic_groups_secrets_config_from_dict = AnthropicGroupsSecretsConfig.from_dict(anthropic_groups_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


