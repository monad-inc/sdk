# ConfluentAuditLogsAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ConfluentAPIKeyVariant**](ConfluentAPIKeyVariant.md) |  | [optional] 
**type** | **str** |  | 

## Example

```python
from monad.models.confluent_audit_logs_auth_config import ConfluentAuditLogsAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ConfluentAuditLogsAuthConfig from a JSON string
confluent_audit_logs_auth_config_instance = ConfluentAuditLogsAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ConfluentAuditLogsAuthConfig.to_json())

# convert the object into a dict
confluent_audit_logs_auth_config_dict = confluent_audit_logs_auth_config_instance.to_dict()
# create an instance of ConfluentAuditLogsAuthConfig from a dict
confluent_audit_logs_auth_config_from_dict = ConfluentAuditLogsAuthConfig.from_dict(confluent_audit_logs_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


