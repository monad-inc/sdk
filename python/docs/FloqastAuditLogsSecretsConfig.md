# FloqastAuditLogsSecretsConfig

FloQast Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.floqast_audit_logs_secrets_config import FloqastAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of FloqastAuditLogsSecretsConfig from a JSON string
floqast_audit_logs_secrets_config_instance = FloqastAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(FloqastAuditLogsSecretsConfig.to_json())

# convert the object into a dict
floqast_audit_logs_secrets_config_dict = floqast_audit_logs_secrets_config_instance.to_dict()
# create an instance of FloqastAuditLogsSecretsConfig from a dict
floqast_audit_logs_secrets_config_from_dict = FloqastAuditLogsSecretsConfig.from_dict(floqast_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


