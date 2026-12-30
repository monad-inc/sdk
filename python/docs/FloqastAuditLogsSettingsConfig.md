# FloqastAuditLogsSettingsConfig

FloQast Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from (RFC3339). If not specified, will start from the current time. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | FloQast data residency region. Must match the region where your FloQast organization is hosted. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.floqast_audit_logs_settings_config import FloqastAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of FloqastAuditLogsSettingsConfig from a JSON string
floqast_audit_logs_settings_config_instance = FloqastAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(FloqastAuditLogsSettingsConfig.to_json())

# convert the object into a dict
floqast_audit_logs_settings_config_dict = floqast_audit_logs_settings_config_instance.to_dict()
# create an instance of FloqastAuditLogsSettingsConfig from a dict
floqast_audit_logs_settings_config_from_dict = FloqastAuditLogsSettingsConfig.from_dict(floqast_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


