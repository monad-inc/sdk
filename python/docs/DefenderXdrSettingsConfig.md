# DefenderXdrSettingsConfig

Microsoft Defender XDR settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**interval** | **int** | How often to check for new alerts in seconds | [optional] 
**tenant_id** | **str** | TenantID is the Azure Active Directory tenant ID | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.defender_xdr_settings_config import DefenderXdrSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of DefenderXdrSettingsConfig from a JSON string
defender_xdr_settings_config_instance = DefenderXdrSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(DefenderXdrSettingsConfig.to_json())

# convert the object into a dict
defender_xdr_settings_config_dict = defender_xdr_settings_config_instance.to_dict()
# create an instance of DefenderXdrSettingsConfig from a dict
defender_xdr_settings_config_from_dict = DefenderXdrSettingsConfig.from_dict(defender_xdr_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


