# DefenderforcloudSettingsConfig

Microsoft Defender For Cloud settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron expression for scheduling the input | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**subscription_id** | **str** | SubscriptionID is the Azure subscription ID | [optional] 
**tenant_id** | **str** | TenantID is the Azure Active Directory tenant ID | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.defenderforcloud_settings_config import DefenderforcloudSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of DefenderforcloudSettingsConfig from a JSON string
defenderforcloud_settings_config_instance = DefenderforcloudSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(DefenderforcloudSettingsConfig.to_json())

# convert the object into a dict
defenderforcloud_settings_config_dict = defenderforcloud_settings_config_instance.to_dict()
# create an instance of DefenderforcloudSettingsConfig from a dict
defenderforcloud_settings_config_from_dict = DefenderforcloudSettingsConfig.from_dict(defenderforcloud_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


