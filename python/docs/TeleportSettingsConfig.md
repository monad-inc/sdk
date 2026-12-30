# TeleportSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**domain** | **str** | Teleport proxy address (e.g., teleport.example.com:443). | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.teleport_settings_config import TeleportSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TeleportSettingsConfig from a JSON string
teleport_settings_config_instance = TeleportSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(TeleportSettingsConfig.to_json())

# convert the object into a dict
teleport_settings_config_dict = teleport_settings_config_instance.to_dict()
# create an instance of TeleportSettingsConfig from a dict
teleport_settings_config_from_dict = TeleportSettingsConfig.from_dict(teleport_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


