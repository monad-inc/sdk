# CaptivateIqAuditLogsSettingsConfig

CaptivateIQ Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync is fetched on the first sync. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.captivate_iq_audit_logs_settings_config import CaptivateIqAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CaptivateIqAuditLogsSettingsConfig from a JSON string
captivate_iq_audit_logs_settings_config_instance = CaptivateIqAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CaptivateIqAuditLogsSettingsConfig.to_json())

# convert the object into a dict
captivate_iq_audit_logs_settings_config_dict = captivate_iq_audit_logs_settings_config_instance.to_dict()
# create an instance of CaptivateIqAuditLogsSettingsConfig from a dict
captivate_iq_audit_logs_settings_config_from_dict = CaptivateIqAuditLogsSettingsConfig.from_dict(captivate_iq_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


