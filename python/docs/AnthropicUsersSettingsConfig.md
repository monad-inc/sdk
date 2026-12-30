# AnthropicUsersSettingsConfig

Anthropic compliance users settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron string for scheduling the ingest of your input | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.anthropic_users_settings_config import AnthropicUsersSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicUsersSettingsConfig from a JSON string
anthropic_users_settings_config_instance = AnthropicUsersSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicUsersSettingsConfig.to_json())

# convert the object into a dict
anthropic_users_settings_config_dict = anthropic_users_settings_config_instance.to_dict()
# create an instance of AnthropicUsersSettingsConfig from a dict
anthropic_users_settings_config_from_dict = AnthropicUsersSettingsConfig.from_dict(anthropic_users_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


