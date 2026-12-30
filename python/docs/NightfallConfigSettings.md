# NightfallConfigSettings

Settings for Nightfall Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Start time for backfilling data | [optional] 
**event_states** | **List[str]** | State of events, can be multiple | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.nightfall_config_settings import NightfallConfigSettings

# TODO update the JSON string below
json = "{}"
# create an instance of NightfallConfigSettings from a JSON string
nightfall_config_settings_instance = NightfallConfigSettings.from_json(json)
# print the JSON string representation of the object
print(NightfallConfigSettings.to_json())

# convert the object into a dict
nightfall_config_settings_dict = nightfall_config_settings_instance.to_dict()
# create an instance of NightfallConfigSettings from a dict
nightfall_config_settings_from_dict = NightfallConfigSettings.from_dict(nightfall_config_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


