# ZendeskAuditLogsClientCredentialsAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | Unique identifier of the Zendesk OAuth client. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.zendesk_audit_logs_client_credentials_auth_config import ZendeskAuditLogsClientCredentialsAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ZendeskAuditLogsClientCredentialsAuthConfig from a JSON string
zendesk_audit_logs_client_credentials_auth_config_instance = ZendeskAuditLogsClientCredentialsAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ZendeskAuditLogsClientCredentialsAuthConfig.to_json())

# convert the object into a dict
zendesk_audit_logs_client_credentials_auth_config_dict = zendesk_audit_logs_client_credentials_auth_config_instance.to_dict()
# create an instance of ZendeskAuditLogsClientCredentialsAuthConfig from a dict
zendesk_audit_logs_client_credentials_auth_config_from_dict = ZendeskAuditLogsClientCredentialsAuthConfig.from_dict(zendesk_audit_logs_client_credentials_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


