# TaniumSettingsConfig

Tanium Endpoints settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | The base URL of your Tanium instance (e.g., &#x60;https://&lt;customerName&gt;-api.cloud.tanium.com&#x60; for cloud or &#x60;https://&lt;server&gt;&#x60; for on-prem) | 
**cron** | **str** | Cron expression for scheduling the input | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.tanium_settings_config import TaniumSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TaniumSettingsConfig from a JSON string
tanium_settings_config_instance = TaniumSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(TaniumSettingsConfig.to_json())

# convert the object into a dict
tanium_settings_config_dict = tanium_settings_config_instance.to_dict()
# create an instance of TaniumSettingsConfig from a dict
tanium_settings_config_from_dict = TaniumSettingsConfig.from_dict(tanium_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


