# ZendeskAuditLogsAPIAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email_address** | **str** | Email address of a Zendesk administrator. | 
**token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.zendesk_audit_logs_api_auth_config import ZendeskAuditLogsAPIAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ZendeskAuditLogsAPIAuthConfig from a JSON string
zendesk_audit_logs_api_auth_config_instance = ZendeskAuditLogsAPIAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ZendeskAuditLogsAPIAuthConfig.to_json())

# convert the object into a dict
zendesk_audit_logs_api_auth_config_dict = zendesk_audit_logs_api_auth_config_instance.to_dict()
# create an instance of ZendeskAuditLogsAPIAuthConfig from a dict
zendesk_audit_logs_api_auth_config_from_dict = ZendeskAuditLogsAPIAuthConfig.from_dict(zendesk_audit_logs_api_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


