# GleanSettingsConfig

Glean Insights settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disable_per_user_insight** | **bool** | If true, suppresses the generation of per-user Insights in the response. Default is false. | [optional] 
**instance** | **str** | The Glean instance name (e.g. mycompany for mycompany-be.glean.com) | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.glean_settings_config import GleanSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GleanSettingsConfig from a JSON string
glean_settings_config_instance = GleanSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GleanSettingsConfig.to_json())

# convert the object into a dict
glean_settings_config_dict = glean_settings_config_instance.to_dict()
# create an instance of GleanSettingsConfig from a dict
glean_settings_config_from_dict = GleanSettingsConfig.from_dict(glean_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


