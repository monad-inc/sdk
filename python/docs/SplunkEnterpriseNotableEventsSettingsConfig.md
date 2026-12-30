# SplunkEnterpriseNotableEventsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron is the schedule for running the input. | 
**host** | **str** | Host is the Splunk hostname without scheme (e.g., localhost or splunk.example.com). | 
**port** | **int** | Port is the Splunk REST API port. Defaults to 8089 if not specified. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**skip_ssl_verification** | **bool** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. | [optional] 

## Example

```python
from monad.models.splunk_enterprise_notable_events_settings_config import SplunkEnterpriseNotableEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkEnterpriseNotableEventsSettingsConfig from a JSON string
splunk_enterprise_notable_events_settings_config_instance = SplunkEnterpriseNotableEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkEnterpriseNotableEventsSettingsConfig.to_json())

# convert the object into a dict
splunk_enterprise_notable_events_settings_config_dict = splunk_enterprise_notable_events_settings_config_instance.to_dict()
# create an instance of SplunkEnterpriseNotableEventsSettingsConfig from a dict
splunk_enterprise_notable_events_settings_config_from_dict = SplunkEnterpriseNotableEventsSettingsConfig.from_dict(splunk_enterprise_notable_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


