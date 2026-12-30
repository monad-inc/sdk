# JamfMobileDevicesSettingsConfig

Jamf Pro Mobile Devices settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | Tenant base URL for the Jamf Pro instance (e.g. https://acme.jamfcloud.com). | 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** | Cron schedule for the mobile devices sync. Jamf recommends no more than one full sync per day. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.jamf_mobile_devices_settings_config import JamfMobileDevicesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JamfMobileDevicesSettingsConfig from a JSON string
jamf_mobile_devices_settings_config_instance = JamfMobileDevicesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JamfMobileDevicesSettingsConfig.to_json())

# convert the object into a dict
jamf_mobile_devices_settings_config_dict = jamf_mobile_devices_settings_config_instance.to_dict()
# create an instance of JamfMobileDevicesSettingsConfig from a dict
jamf_mobile_devices_settings_config_from_dict = JamfMobileDevicesSettingsConfig.from_dict(jamf_mobile_devices_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


