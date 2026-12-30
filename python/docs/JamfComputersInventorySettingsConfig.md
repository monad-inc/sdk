# JamfComputersInventorySettingsConfig

Jamf Pro Computers Inventory settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | Tenant base URL for the Jamf Pro instance (e.g. https://acme.jamfcloud.com). | 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** | Cron schedule for the inventory sync. Jamf recommends no more than one full sync per day. | 
**sections** | **List[str]** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.jamf_computers_inventory_settings_config import JamfComputersInventorySettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JamfComputersInventorySettingsConfig from a JSON string
jamf_computers_inventory_settings_config_instance = JamfComputersInventorySettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JamfComputersInventorySettingsConfig.to_json())

# convert the object into a dict
jamf_computers_inventory_settings_config_dict = jamf_computers_inventory_settings_config_instance.to_dict()
# create an instance of JamfComputersInventorySettingsConfig from a dict
jamf_computers_inventory_settings_config_from_dict = JamfComputersInventorySettingsConfig.from_dict(jamf_computers_inventory_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


