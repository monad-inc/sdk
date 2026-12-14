# Rapid7InsightidrSettingsConfig

Rapid7 InsightIDR Output Settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**webhook_url** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.rapid7_insightidr_settings_config import Rapid7InsightidrSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of Rapid7InsightidrSettingsConfig from a JSON string
rapid7_insightidr_settings_config_instance = Rapid7InsightidrSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(Rapid7InsightidrSettingsConfig.to_json())

# convert the object into a dict
rapid7_insightidr_settings_config_dict = rapid7_insightidr_settings_config_instance.to_dict()
# create an instance of Rapid7InsightidrSettingsConfig from a dict
rapid7_insightidr_settings_config_from_dict = Rapid7InsightidrSettingsConfig.from_dict(rapid7_insightidr_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


