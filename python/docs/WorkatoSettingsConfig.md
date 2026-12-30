# WorkatoSettingsConfig

Workato Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Start time for backfilling data. If not specified, a full sync of data up to now would be performed on the first sync. All syncs thereafter will be incremental. | [optional] 
**base_url** | **str** | The base URL of your Workato instance. This varies by region (e.g., https://www.workato.com for US, https://app.eu.workato.com for EU, https://app.sg.workato.com for Singapore). | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.workato_settings_config import WorkatoSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WorkatoSettingsConfig from a JSON string
workato_settings_config_instance = WorkatoSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(WorkatoSettingsConfig.to_json())

# convert the object into a dict
workato_settings_config_dict = workato_settings_config_instance.to_dict()
# create an instance of WorkatoSettingsConfig from a dict
workato_settings_config_from_dict = WorkatoSettingsConfig.from_dict(workato_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


