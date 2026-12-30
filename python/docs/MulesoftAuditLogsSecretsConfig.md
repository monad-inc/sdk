# MulesoftAuditLogsSecretsConfig

MuleSoft Anypoint Platform audit logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.mulesoft_audit_logs_secrets_config import MulesoftAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MulesoftAuditLogsSecretsConfig from a JSON string
mulesoft_audit_logs_secrets_config_instance = MulesoftAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(MulesoftAuditLogsSecretsConfig.to_json())

# convert the object into a dict
mulesoft_audit_logs_secrets_config_dict = mulesoft_audit_logs_secrets_config_instance.to_dict()
# create an instance of MulesoftAuditLogsSecretsConfig from a dict
mulesoft_audit_logs_secrets_config_from_dict = MulesoftAuditLogsSecretsConfig.from_dict(mulesoft_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


