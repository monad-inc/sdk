# SailpointEventsSettingsConfig

SailPoint Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from | [optional] 
**cloud_type** | **str** | Which SailPoint cloud your tenant is hosted in. Defaults to Commercial. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**search_delay_minutes** | **int** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. | [optional] 
**tenant** | **str** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.sailpoint_events_settings_config import SailpointEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SailpointEventsSettingsConfig from a JSON string
sailpoint_events_settings_config_instance = SailpointEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SailpointEventsSettingsConfig.to_json())

# convert the object into a dict
sailpoint_events_settings_config_dict = sailpoint_events_settings_config_instance.to_dict()
# create an instance of SailpointEventsSettingsConfig from a dict
sailpoint_events_settings_config_from_dict = SailpointEventsSettingsConfig.from_dict(sailpoint_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


