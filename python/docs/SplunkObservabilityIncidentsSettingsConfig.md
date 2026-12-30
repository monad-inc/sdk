# SplunkObservabilityIncidentsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron is the schedule for running the input. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**realm** | **str** | Realm is the Splunk Observability Cloud realm (e.g., us0, us1, eu0). | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData enables synthetic demo data generation for testing. | [optional] 

## Example

```python
from monad.models.splunk_observability_incidents_settings_config import SplunkObservabilityIncidentsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkObservabilityIncidentsSettingsConfig from a JSON string
splunk_observability_incidents_settings_config_instance = SplunkObservabilityIncidentsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkObservabilityIncidentsSettingsConfig.to_json())

# convert the object into a dict
splunk_observability_incidents_settings_config_dict = splunk_observability_incidents_settings_config_instance.to_dict()
# create an instance of SplunkObservabilityIncidentsSettingsConfig from a dict
splunk_observability_incidents_settings_config_from_dict = SplunkObservabilityIncidentsSettingsConfig.from_dict(splunk_observability_incidents_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


