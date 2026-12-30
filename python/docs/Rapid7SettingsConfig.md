# Rapid7SettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | Base URL of the InsightVM console (e.g. https://insightvm.example.com:3780). | 
**cron** | **str** | Cron expression for scheduling the input | [optional] 
**insecure_skip_verify** | **bool** | Allow connections to consoles with self-signed or private-CA TLS certificates. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.rapid7_settings_config import Rapid7SettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of Rapid7SettingsConfig from a JSON string
rapid7_settings_config_instance = Rapid7SettingsConfig.from_json(json)
# print the JSON string representation of the object
print(Rapid7SettingsConfig.to_json())

# convert the object into a dict
rapid7_settings_config_dict = rapid7_settings_config_instance.to_dict()
# create an instance of Rapid7SettingsConfig from a dict
rapid7_settings_config_from_dict = Rapid7SettingsConfig.from_dict(rapid7_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


