# WorkivaActivityLogsSettingsConfig

Workiva Activity Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from | [optional] 
**client_id** | **str** | OAuth2 Client ID for authenticating with the Workiva API | 
**organization_id** | **str** | The Workiva organization ID to fetch activity logs from | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.workiva_activity_logs_settings_config import WorkivaActivityLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WorkivaActivityLogsSettingsConfig from a JSON string
workiva_activity_logs_settings_config_instance = WorkivaActivityLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(WorkivaActivityLogsSettingsConfig.to_json())

# convert the object into a dict
workiva_activity_logs_settings_config_dict = workiva_activity_logs_settings_config_instance.to_dict()
# create an instance of WorkivaActivityLogsSettingsConfig from a dict
workiva_activity_logs_settings_config_from_dict = WorkivaActivityLogsSettingsConfig.from_dict(workiva_activity_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


