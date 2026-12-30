# JamfUsersSettingsConfig

Jamf Pro Users settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | Tenant base URL for the Jamf Pro instance (e.g. https://acme.jamfcloud.com). | 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** | Cron schedule for the users sync. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.jamf_users_settings_config import JamfUsersSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JamfUsersSettingsConfig from a JSON string
jamf_users_settings_config_instance = JamfUsersSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JamfUsersSettingsConfig.to_json())

# convert the object into a dict
jamf_users_settings_config_dict = jamf_users_settings_config_instance.to_dict()
# create an instance of JamfUsersSettingsConfig from a dict
jamf_users_settings_config_from_dict = JamfUsersSettingsConfig.from_dict(jamf_users_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


