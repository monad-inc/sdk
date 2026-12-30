# ZendeskAuditLogsOAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.zendesk_audit_logs_o_auth_config import ZendeskAuditLogsOAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ZendeskAuditLogsOAuthConfig from a JSON string
zendesk_audit_logs_o_auth_config_instance = ZendeskAuditLogsOAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ZendeskAuditLogsOAuthConfig.to_json())

# convert the object into a dict
zendesk_audit_logs_o_auth_config_dict = zendesk_audit_logs_o_auth_config_instance.to_dict()
# create an instance of ZendeskAuditLogsOAuthConfig from a dict
zendesk_audit_logs_o_auth_config_from_dict = ZendeskAuditLogsOAuthConfig.from_dict(zendesk_audit_logs_o_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


