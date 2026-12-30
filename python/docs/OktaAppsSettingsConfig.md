# OktaAppsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** |  | 
**org_url** | **str** | The URL of the Okta organization | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.okta_apps_settings_config import OktaAppsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OktaAppsSettingsConfig from a JSON string
okta_apps_settings_config_instance = OktaAppsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OktaAppsSettingsConfig.to_json())

# convert the object into a dict
okta_apps_settings_config_dict = okta_apps_settings_config_instance.to_dict()
# create an instance of OktaAppsSettingsConfig from a dict
okta_apps_settings_config_from_dict = OktaAppsSettingsConfig.from_dict(okta_apps_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


