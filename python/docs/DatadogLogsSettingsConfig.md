# DatadogLogsSettingsConfig

Datadog Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**application_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from (RFC 3339). | [optional] 
**indexes** | **List[str]** | Log indexes to search; empty searches all indexes. | [optional] 
**query** | **str** | Log search query; empty matches all logs. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**site** | **str** | Datadog site the organization is hosted on. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.datadog_logs_settings_config import DatadogLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogLogsSettingsConfig from a JSON string
datadog_logs_settings_config_instance = DatadogLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(DatadogLogsSettingsConfig.to_json())

# convert the object into a dict
datadog_logs_settings_config_dict = datadog_logs_settings_config_instance.to_dict()
# create an instance of DatadogLogsSettingsConfig from a dict
datadog_logs_settings_config_from_dict = DatadogLogsSettingsConfig.from_dict(datadog_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


