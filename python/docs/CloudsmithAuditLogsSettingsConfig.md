# CloudsmithAuditLogsSettingsConfig

Cloudsmith Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from (RFC3339 format, e.g., \&quot;2024-01-01T00:00:00Z\&quot;). If not specified, all available audit logs are fetched on the first sync. | [optional] 
**organization** | **str** | The Cloudsmith organization slug (e.g., \&quot;my-org\&quot;). This is found in your Cloudsmith organization URL. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.cloudsmith_audit_logs_settings_config import CloudsmithAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CloudsmithAuditLogsSettingsConfig from a JSON string
cloudsmith_audit_logs_settings_config_instance = CloudsmithAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CloudsmithAuditLogsSettingsConfig.to_json())

# convert the object into a dict
cloudsmith_audit_logs_settings_config_dict = cloudsmith_audit_logs_settings_config_instance.to_dict()
# create an instance of CloudsmithAuditLogsSettingsConfig from a dict
cloudsmith_audit_logs_settings_config_from_dict = CloudsmithAuditLogsSettingsConfig.from_dict(cloudsmith_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


