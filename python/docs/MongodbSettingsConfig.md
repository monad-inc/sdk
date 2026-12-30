# MongodbSettingsConfig

MongoDB Organization Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.mongodb_settings_config import MongodbSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MongodbSettingsConfig from a JSON string
mongodb_settings_config_instance = MongodbSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MongodbSettingsConfig.to_json())

# convert the object into a dict
mongodb_settings_config_dict = mongodb_settings_config_instance.to_dict()
# create an instance of MongodbSettingsConfig from a dict
mongodb_settings_config_from_dict = MongodbSettingsConfig.from_dict(mongodb_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


