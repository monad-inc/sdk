# JobrunrSettingsConfig

JobRunr Pro input settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**base_url** | **str** | Base URL of the self-hosted JobRunr Pro dashboard (e.g. https://jobrunr.example.com). | 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**username** | **str** | HTTP Basic Auth username for the JobRunr Pro dashboard. | 

## Example

```python
from monad.models.jobrunr_settings_config import JobrunrSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JobrunrSettingsConfig from a JSON string
jobrunr_settings_config_instance = JobrunrSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JobrunrSettingsConfig.to_json())

# convert the object into a dict
jobrunr_settings_config_dict = jobrunr_settings_config_instance.to_dict()
# create an instance of JobrunrSettingsConfig from a dict
jobrunr_settings_config_from_dict = JobrunrSettingsConfig.from_dict(jobrunr_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


