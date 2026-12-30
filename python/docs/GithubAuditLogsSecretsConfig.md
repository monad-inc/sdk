# GithubAuditLogsSecretsConfig

GitHub audit logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**personal_access_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.github_audit_logs_secrets_config import GithubAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubAuditLogsSecretsConfig from a JSON string
github_audit_logs_secrets_config_instance = GithubAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(GithubAuditLogsSecretsConfig.to_json())

# convert the object into a dict
github_audit_logs_secrets_config_dict = github_audit_logs_secrets_config_instance.to_dict()
# create an instance of GithubAuditLogsSecretsConfig from a dict
github_audit_logs_secrets_config_from_dict = GithubAuditLogsSecretsConfig.from_dict(github_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


