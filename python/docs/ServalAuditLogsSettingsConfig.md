# ServalAuditLogsSettingsConfig

Serval Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** |  | [optional] 
**client_id** | **str** | Client ID of a Serval organization-scoped API key. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | Data residency region of the Serval organization; picks the API base URL. | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.serval_audit_logs_settings_config import ServalAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ServalAuditLogsSettingsConfig from a JSON string
serval_audit_logs_settings_config_instance = ServalAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ServalAuditLogsSettingsConfig.to_json())

# convert the object into a dict
serval_audit_logs_settings_config_dict = serval_audit_logs_settings_config_instance.to_dict()
# create an instance of ServalAuditLogsSettingsConfig from a dict
serval_audit_logs_settings_config_from_dict = ServalAuditLogsSettingsConfig.from_dict(serval_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


