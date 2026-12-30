# VeracodeApplicationsSettingsConfig

Veracode applications settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron string for scheduling the ingest of your input. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | Region selects the Veracode API endpoint. Must be \&quot;US\&quot; or \&quot;EU\&quot;. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.veracode_applications_settings_config import VeracodeApplicationsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of VeracodeApplicationsSettingsConfig from a JSON string
veracode_applications_settings_config_instance = VeracodeApplicationsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(VeracodeApplicationsSettingsConfig.to_json())

# convert the object into a dict
veracode_applications_settings_config_dict = veracode_applications_settings_config_instance.to_dict()
# create an instance of VeracodeApplicationsSettingsConfig from a dict
veracode_applications_settings_config_from_dict = VeracodeApplicationsSettingsConfig.from_dict(veracode_applications_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


