# AnaplanAuditLogsSettingsConfig

Anaplan Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth** | [**AnaplanAuthConfig**](AnaplanAuthConfig.md) |  | 
**auth_url** | **str** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. | [optional] 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, no past records are fetched; subsequent syncs are incremental. | [optional] 
**event_type** | **str** | Category of audit events to collect. Defaults to all. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.anaplan_audit_logs_settings_config import AnaplanAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnaplanAuditLogsSettingsConfig from a JSON string
anaplan_audit_logs_settings_config_instance = AnaplanAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AnaplanAuditLogsSettingsConfig.to_json())

# convert the object into a dict
anaplan_audit_logs_settings_config_dict = anaplan_audit_logs_settings_config_instance.to_dict()
# create an instance of AnaplanAuditLogsSettingsConfig from a dict
anaplan_audit_logs_settings_config_from_dict = AnaplanAuditLogsSettingsConfig.from_dict(anaplan_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


