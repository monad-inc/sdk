# UpwindSecurityInventoryAssetsSettingsConfig

Upwind Security Inventory Assets settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cloud_provider** | **str** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. | 
**cron** | **str** | Cron expression defining the polling interval (5-field, standard syntax). | 
**organization_id** | **str** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.upwind_security_inventory_assets_settings_config import UpwindSecurityInventoryAssetsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of UpwindSecurityInventoryAssetsSettingsConfig from a JSON string
upwind_security_inventory_assets_settings_config_instance = UpwindSecurityInventoryAssetsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(UpwindSecurityInventoryAssetsSettingsConfig.to_json())

# convert the object into a dict
upwind_security_inventory_assets_settings_config_dict = upwind_security_inventory_assets_settings_config_instance.to_dict()
# create an instance of UpwindSecurityInventoryAssetsSettingsConfig from a dict
upwind_security_inventory_assets_settings_config_from_dict = UpwindSecurityInventoryAssetsSettingsConfig.from_dict(upwind_security_inventory_assets_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


