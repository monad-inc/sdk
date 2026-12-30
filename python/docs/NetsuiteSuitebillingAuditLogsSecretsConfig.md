# NetsuiteSuitebillingAuditLogsSecretsConfig

NetSuite SuiteBilling Audit Logs Secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.netsuite_suitebilling_audit_logs_secrets_config import NetsuiteSuitebillingAuditLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of NetsuiteSuitebillingAuditLogsSecretsConfig from a JSON string
netsuite_suitebilling_audit_logs_secrets_config_instance = NetsuiteSuitebillingAuditLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(NetsuiteSuitebillingAuditLogsSecretsConfig.to_json())

# convert the object into a dict
netsuite_suitebilling_audit_logs_secrets_config_dict = netsuite_suitebilling_audit_logs_secrets_config_instance.to_dict()
# create an instance of NetsuiteSuitebillingAuditLogsSecretsConfig from a dict
netsuite_suitebilling_audit_logs_secrets_config_from_dict = NetsuiteSuitebillingAuditLogsSecretsConfig.from_dict(netsuite_suitebilling_audit_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


