# ZendeskAuditLogsAuthConfig

How the input authenticates with Zendesk.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_auth** | [**ZendeskAuditLogsAPIAuthConfig**](ZendeskAuditLogsAPIAuthConfig.md) |  | [optional] 
**auth_type** | [**ZendeskAuditLogsAuthType**](ZendeskAuditLogsAuthType.md) |  | 
**client_credentials** | [**ZendeskAuditLogsClientCredentialsAuthConfig**](ZendeskAuditLogsClientCredentialsAuthConfig.md) |  | [optional] 
**oauth** | [**ZendeskAuditLogsOAuthConfig**](ZendeskAuditLogsOAuthConfig.md) |  | [optional] 

## Example

```python
from monad.models.zendesk_audit_logs_auth_config import ZendeskAuditLogsAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ZendeskAuditLogsAuthConfig from a JSON string
zendesk_audit_logs_auth_config_instance = ZendeskAuditLogsAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ZendeskAuditLogsAuthConfig.to_json())

# convert the object into a dict
zendesk_audit_logs_auth_config_dict = zendesk_audit_logs_auth_config_instance.to_dict()
# create an instance of ZendeskAuditLogsAuthConfig from a dict
zendesk_audit_logs_auth_config_from_dict = ZendeskAuditLogsAuthConfig.from_dict(zendesk_audit_logs_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


