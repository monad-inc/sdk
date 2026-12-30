# SplunkSoarSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | BaseURL is the base URL of the Splunk SOAR instance. | [optional] 
**cron** | **str** | Cron is the schedule for running the input. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData enables synthetic demo data generation for testing. | [optional] 

## Example

```python
from monad.models.splunk_soar_settings_config import SplunkSoarSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkSoarSettingsConfig from a JSON string
splunk_soar_settings_config_instance = SplunkSoarSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkSoarSettingsConfig.to_json())

# convert the object into a dict
splunk_soar_settings_config_dict = splunk_soar_settings_config_instance.to_dict()
# create an instance of SplunkSoarSettingsConfig from a dict
splunk_soar_settings_config_from_dict = SplunkSoarSettingsConfig.from_dict(splunk_soar_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


