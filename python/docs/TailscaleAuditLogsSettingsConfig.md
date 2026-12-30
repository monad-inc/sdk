# TailscaleAuditLogsSettingsConfig

Tailscale Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Backfill start time in RFC3339 format (optional). If not provided, starts from 90 days ago (API limit). | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**tailnet_id** | **str** | Your Tailnet ID. Find it in the Tailscale admin console under Settings &gt; General. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.tailscale_audit_logs_settings_config import TailscaleAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TailscaleAuditLogsSettingsConfig from a JSON string
tailscale_audit_logs_settings_config_instance = TailscaleAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(TailscaleAuditLogsSettingsConfig.to_json())

# convert the object into a dict
tailscale_audit_logs_settings_config_dict = tailscale_audit_logs_settings_config_instance.to_dict()
# create an instance of TailscaleAuditLogsSettingsConfig from a dict
tailscale_audit_logs_settings_config_from_dict = TailscaleAuditLogsSettingsConfig.from_dict(tailscale_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


