# PasswordSettingsConfig

1password Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Start time for backfilling data | [optional] 
**base_url** | **str** | URL of the organization | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.password_settings_config import PasswordSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PasswordSettingsConfig from a JSON string
password_settings_config_instance = PasswordSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(PasswordSettingsConfig.to_json())

# convert the object into a dict
password_settings_config_dict = password_settings_config_instance.to_dict()
# create an instance of PasswordSettingsConfig from a dict
password_settings_config_from_dict = PasswordSettingsConfig.from_dict(password_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


