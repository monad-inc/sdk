# OpenaiComplianceLogsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from. Defaults to the current time; log files are retained for 30 days. | [optional] 
**cron** | **str** | Optional cron schedule to control polling cadence. Blank keeps the default continuous polling. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**source** | [**OpenaiComplianceLogsSourceConfig**](OpenaiComplianceLogsSourceConfig.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.openai_compliance_logs_settings_config import OpenaiComplianceLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiComplianceLogsSettingsConfig from a JSON string
openai_compliance_logs_settings_config_instance = OpenaiComplianceLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OpenaiComplianceLogsSettingsConfig.to_json())

# convert the object into a dict
openai_compliance_logs_settings_config_dict = openai_compliance_logs_settings_config_instance.to_dict()
# create an instance of OpenaiComplianceLogsSettingsConfig from a dict
openai_compliance_logs_settings_config_from_dict = OpenaiComplianceLogsSettingsConfig.from_dict(openai_compliance_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


