# JumpcloudEventsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync 15 days of data is fetched on the first sync. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**service** | **str** | Service to query events for. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.jumpcloud_events_settings_config import JumpcloudEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JumpcloudEventsSettingsConfig from a JSON string
jumpcloud_events_settings_config_instance = JumpcloudEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JumpcloudEventsSettingsConfig.to_json())

# convert the object into a dict
jumpcloud_events_settings_config_dict = jumpcloud_events_settings_config_instance.to_dict()
# create an instance of JumpcloudEventsSettingsConfig from a dict
jumpcloud_events_settings_config_from_dict = JumpcloudEventsSettingsConfig.from_dict(jumpcloud_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


