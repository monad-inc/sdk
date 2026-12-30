# KolideAuditLogsSecretsConfig

Kolide Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.kolide_audit_logs_secrets_config import KolideAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of KolideAuditLogsSecretsConfig from a JSON string
kolide_audit_logs_secrets_config_instance = KolideAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(KolideAuditLogsSecretsConfig.to_json())

# convert the object into a dict
kolide_audit_logs_secrets_config_dict = kolide_audit_logs_secrets_config_instance.to_dict()
# create an instance of KolideAuditLogsSecretsConfig from a dict
kolide_audit_logs_secrets_config_from_dict = KolideAuditLogsSecretsConfig.from_dict(kolide_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


