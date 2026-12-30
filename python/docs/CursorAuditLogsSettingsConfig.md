# CursorAuditLogsSettingsConfig

Cursor Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, syncing starts from now (no past records fetched); subsequent syncs are incremental. Matches the shared DefaultBackfillTimeFieldMeta contract. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.cursor_audit_logs_settings_config import CursorAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CursorAuditLogsSettingsConfig from a JSON string
cursor_audit_logs_settings_config_instance = CursorAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CursorAuditLogsSettingsConfig.to_json())

# convert the object into a dict
cursor_audit_logs_settings_config_dict = cursor_audit_logs_settings_config_instance.to_dict()
# create an instance of CursorAuditLogsSettingsConfig from a dict
cursor_audit_logs_settings_config_from_dict = CursorAuditLogsSettingsConfig.from_dict(cursor_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


