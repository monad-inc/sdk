# WellsfargoSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_info** | **str** | Account Info - Colon separated strings containing Bank ID and Account Number | 
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**gateway_entity_id** | **str** | Entity ID provided by Wells Fargo during initial company setup | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.wellsfargo_settings_config import WellsfargoSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WellsfargoSettingsConfig from a JSON string
wellsfargo_settings_config_instance = WellsfargoSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(WellsfargoSettingsConfig.to_json())

# convert the object into a dict
wellsfargo_settings_config_dict = wellsfargo_settings_config_instance.to_dict()
# create an instance of WellsfargoSettingsConfig from a dict
wellsfargo_settings_config_from_dict = WellsfargoSettingsConfig.from_dict(wellsfargo_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


