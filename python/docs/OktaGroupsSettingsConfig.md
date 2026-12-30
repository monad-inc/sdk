# OktaGroupsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** |  | 
**org_url** | **str** | The URL of the Okta organization | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.okta_groups_settings_config import OktaGroupsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OktaGroupsSettingsConfig from a JSON string
okta_groups_settings_config_instance = OktaGroupsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OktaGroupsSettingsConfig.to_json())

# convert the object into a dict
okta_groups_settings_config_dict = okta_groups_settings_config_instance.to_dict()
# create an instance of OktaGroupsSettingsConfig from a dict
okta_groups_settings_config_from_dict = OktaGroupsSettingsConfig.from_dict(okta_groups_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


