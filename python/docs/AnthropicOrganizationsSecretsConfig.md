# AnthropicOrganizationsSecretsConfig

Anthropic compliance organizations secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compliance_access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.anthropic_organizations_secrets_config import AnthropicOrganizationsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicOrganizationsSecretsConfig from a JSON string
anthropic_organizations_secrets_config_instance = AnthropicOrganizationsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicOrganizationsSecretsConfig.to_json())

# convert the object into a dict
anthropic_organizations_secrets_config_dict = anthropic_organizations_secrets_config_instance.to_dict()
# create an instance of AnthropicOrganizationsSecretsConfig from a dict
anthropic_organizations_secrets_config_from_dict = AnthropicOrganizationsSecretsConfig.from_dict(anthropic_organizations_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


