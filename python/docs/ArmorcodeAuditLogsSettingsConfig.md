# ArmorcodeAuditLogsSettingsConfig

ArmorCode Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**audit_log_level** | [**ArmorcodeAuditLogsAuditLogLevel**](ArmorcodeAuditLogsAuditLogLevel.md) |  | 
**backfill_start_time** | **str** |  | [optional] 
**base_url** | **str** | Base URL of the ArmorCode instance: app (US, default), eu, or &lt;customername&gt;.armorcode.com for a private instance. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.armorcode_audit_logs_settings_config import ArmorcodeAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ArmorcodeAuditLogsSettingsConfig from a JSON string
armorcode_audit_logs_settings_config_instance = ArmorcodeAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ArmorcodeAuditLogsSettingsConfig.to_json())

# convert the object into a dict
armorcode_audit_logs_settings_config_dict = armorcode_audit_logs_settings_config_instance.to_dict()
# create an instance of ArmorcodeAuditLogsSettingsConfig from a dict
armorcode_audit_logs_settings_config_from_dict = ArmorcodeAuditLogsSettingsConfig.from_dict(armorcode_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


