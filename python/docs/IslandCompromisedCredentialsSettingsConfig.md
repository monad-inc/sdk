# IslandCompromisedCredentialsSettingsConfig

Island Enterprise Browser compromised credentials settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** |  | [optional] 
**region** | [**IslandBrowserRegion**](IslandBrowserRegion.md) |  | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.island_compromised_credentials_settings_config import IslandCompromisedCredentialsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of IslandCompromisedCredentialsSettingsConfig from a JSON string
island_compromised_credentials_settings_config_instance = IslandCompromisedCredentialsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(IslandCompromisedCredentialsSettingsConfig.to_json())

# convert the object into a dict
island_compromised_credentials_settings_config_dict = island_compromised_credentials_settings_config_instance.to_dict()
# create an instance of IslandCompromisedCredentialsSettingsConfig from a dict
island_compromised_credentials_settings_config_from_dict = IslandCompromisedCredentialsSettingsConfig.from_dict(island_compromised_credentials_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


