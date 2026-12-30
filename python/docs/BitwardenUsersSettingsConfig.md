# BitwardenUsersSettingsConfig

Bitwarden Users settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | Base URL for self-hosted Bitwarden instance (required if region is SelfHosted) | [optional] 
**cron** | **str** |  | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | Region of the Bitwarden instance: US, EU, or SelfHosted (default: US) | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.bitwarden_users_settings_config import BitwardenUsersSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of BitwardenUsersSettingsConfig from a JSON string
bitwarden_users_settings_config_instance = BitwardenUsersSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(BitwardenUsersSettingsConfig.to_json())

# convert the object into a dict
bitwarden_users_settings_config_dict = bitwarden_users_settings_config_instance.to_dict()
# create an instance of BitwardenUsersSettingsConfig from a dict
bitwarden_users_settings_config_from_dict = BitwardenUsersSettingsConfig.from_dict(bitwarden_users_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


