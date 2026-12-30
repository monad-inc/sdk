# AppleBusinessAuditEventsSecretsConfig

Apple Business Audit Events secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**key_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.apple_business_audit_events_secrets_config import AppleBusinessAuditEventsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AppleBusinessAuditEventsSecretsConfig from a JSON string
apple_business_audit_events_secrets_config_instance = AppleBusinessAuditEventsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AppleBusinessAuditEventsSecretsConfig.to_json())

# convert the object into a dict
apple_business_audit_events_secrets_config_dict = apple_business_audit_events_secrets_config_instance.to_dict()
# create an instance of AppleBusinessAuditEventsSecretsConfig from a dict
apple_business_audit_events_secrets_config_from_dict = AppleBusinessAuditEventsSecretsConfig.from_dict(apple_business_audit_events_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


