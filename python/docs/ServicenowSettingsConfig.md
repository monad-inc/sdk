# ServicenowSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, data is fetched from the time the input is first run. | [optional] 
**instance_name** | **str** | The subdomain of your ServiceNow URL only — e.g. for https://dev279154.service-now.com/, enter \&quot;dev279154\&quot;. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.servicenow_settings_config import ServicenowSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ServicenowSettingsConfig from a JSON string
servicenow_settings_config_instance = ServicenowSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ServicenowSettingsConfig.to_json())

# convert the object into a dict
servicenow_settings_config_dict = servicenow_settings_config_instance.to_dict()
# create an instance of ServicenowSettingsConfig from a dict
servicenow_settings_config_from_dict = ServicenowSettingsConfig.from_dict(servicenow_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


