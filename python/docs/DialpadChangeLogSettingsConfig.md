# DialpadChangeLogSettingsConfig

Dialpad Change Log settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.dialpad_change_log_settings_config import DialpadChangeLogSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of DialpadChangeLogSettingsConfig from a JSON string
dialpad_change_log_settings_config_instance = DialpadChangeLogSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(DialpadChangeLogSettingsConfig.to_json())

# convert the object into a dict
dialpad_change_log_settings_config_dict = dialpad_change_log_settings_config_instance.to_dict()
# create an instance of DialpadChangeLogSettingsConfig from a dict
dialpad_change_log_settings_config_from_dict = DialpadChangeLogSettingsConfig.from_dict(dialpad_change_log_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


