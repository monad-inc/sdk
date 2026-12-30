# IslandUsersSettingsConfig

Island Enterprise Browser users settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** |  | 
**region** | [**IslandBrowserRegion**](IslandBrowserRegion.md) |  | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.island_users_settings_config import IslandUsersSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of IslandUsersSettingsConfig from a JSON string
island_users_settings_config_instance = IslandUsersSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(IslandUsersSettingsConfig.to_json())

# convert the object into a dict
island_users_settings_config_dict = island_users_settings_config_instance.to_dict()
# create an instance of IslandUsersSettingsConfig from a dict
island_users_settings_config_from_dict = IslandUsersSettingsConfig.from_dict(island_users_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


