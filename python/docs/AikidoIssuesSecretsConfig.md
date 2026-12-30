# AikidoIssuesSecretsConfig

Aikido Issues secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.aikido_issues_secrets_config import AikidoIssuesSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoIssuesSecretsConfig from a JSON string
aikido_issues_secrets_config_instance = AikidoIssuesSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoIssuesSecretsConfig.to_json())

# convert the object into a dict
aikido_issues_secrets_config_dict = aikido_issues_secrets_config_instance.to_dict()
# create an instance of AikidoIssuesSecretsConfig from a dict
aikido_issues_secrets_config_from_dict = AikidoIssuesSecretsConfig.from_dict(aikido_issues_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


