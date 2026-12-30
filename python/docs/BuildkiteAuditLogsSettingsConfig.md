# BuildkiteAuditLogsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date (RFC3339) to start fetching data from. If not specified, syncing starts from the current time and no past records are backfilled. All syncs thereafter are incremental. | [optional] 
**org_slug** | **str** | The URL slug of your Buildkite organizations | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 

## Example

```python
from monad.models.buildkite_audit_logs_settings_config import BuildkiteAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of BuildkiteAuditLogsSettingsConfig from a JSON string
buildkite_audit_logs_settings_config_instance = BuildkiteAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(BuildkiteAuditLogsSettingsConfig.to_json())

# convert the object into a dict
buildkite_audit_logs_settings_config_dict = buildkite_audit_logs_settings_config_instance.to_dict()
# create an instance of BuildkiteAuditLogsSettingsConfig from a dict
buildkite_audit_logs_settings_config_from_dict = BuildkiteAuditLogsSettingsConfig.from_dict(buildkite_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


