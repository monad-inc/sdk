# AikidoOauthIssuesSecretsConfig

Aikido Issues (OAuth) secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**oauth_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.aikido_oauth_issues_secrets_config import AikidoOauthIssuesSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoOauthIssuesSecretsConfig from a JSON string
aikido_oauth_issues_secrets_config_instance = AikidoOauthIssuesSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoOauthIssuesSecretsConfig.to_json())

# convert the object into a dict
aikido_oauth_issues_secrets_config_dict = aikido_oauth_issues_secrets_config_instance.to_dict()
# create an instance of AikidoOauthIssuesSecretsConfig from a dict
aikido_oauth_issues_secrets_config_from_dict = AikidoOauthIssuesSecretsConfig.from_dict(aikido_oauth_issues_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


