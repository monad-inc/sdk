# OpenaiAuditLogsSecretConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.openai_audit_logs_secret_config import OpenaiAuditLogsSecretConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiAuditLogsSecretConfig from a JSON string
openai_audit_logs_secret_config_instance = OpenaiAuditLogsSecretConfig.from_json(json)
# print the JSON string representation of the object
print(OpenaiAuditLogsSecretConfig.to_json())

# convert the object into a dict
openai_audit_logs_secret_config_dict = openai_audit_logs_secret_config_instance.to_dict()
# create an instance of OpenaiAuditLogsSecretConfig from a dict
openai_audit_logs_secret_config_from_dict = OpenaiAuditLogsSecretConfig.from_dict(openai_audit_logs_secret_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


