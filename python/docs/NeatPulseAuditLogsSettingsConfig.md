# NeatPulseAuditLogsSettingsConfig

Neat Pulse Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** |  | [optional] 
**org_id** | **str** | Neat Pulse organisation ID (path parameter). An API key is bound to exactly one org, so this must be supplied per input instance. | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.neat_pulse_audit_logs_settings_config import NeatPulseAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of NeatPulseAuditLogsSettingsConfig from a JSON string
neat_pulse_audit_logs_settings_config_instance = NeatPulseAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(NeatPulseAuditLogsSettingsConfig.to_json())

# convert the object into a dict
neat_pulse_audit_logs_settings_config_dict = neat_pulse_audit_logs_settings_config_instance.to_dict()
# create an instance of NeatPulseAuditLogsSettingsConfig from a dict
neat_pulse_audit_logs_settings_config_from_dict = NeatPulseAuditLogsSettingsConfig.from_dict(neat_pulse_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


