# RdsAuditLogsSecretsConfig

AWS RDS Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.rds_audit_logs_secrets_config import RdsAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RdsAuditLogsSecretsConfig from a JSON string
rds_audit_logs_secrets_config_instance = RdsAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(RdsAuditLogsSecretsConfig.to_json())

# convert the object into a dict
rds_audit_logs_secrets_config_dict = rds_audit_logs_secrets_config_instance.to_dict()
# create an instance of RdsAuditLogsSecretsConfig from a dict
rds_audit_logs_secrets_config_from_dict = RdsAuditLogsSecretsConfig.from_dict(rds_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


