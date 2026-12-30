# CaptivateIqAuditLogsSecretsConfig

CaptivateIQ Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.captivate_iq_audit_logs_secrets_config import CaptivateIqAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CaptivateIqAuditLogsSecretsConfig from a JSON string
captivate_iq_audit_logs_secrets_config_instance = CaptivateIqAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CaptivateIqAuditLogsSecretsConfig.to_json())

# convert the object into a dict
captivate_iq_audit_logs_secrets_config_dict = captivate_iq_audit_logs_secrets_config_instance.to_dict()
# create an instance of CaptivateIqAuditLogsSecretsConfig from a dict
captivate_iq_audit_logs_secrets_config_from_dict = CaptivateIqAuditLogsSecretsConfig.from_dict(captivate_iq_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


