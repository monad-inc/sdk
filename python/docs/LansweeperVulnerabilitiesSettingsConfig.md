# LansweeperVulnerabilitiesSettingsConfig

Lansweeper vulnerabilities settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron expression defining how often the full vulnerability inventory is re-listed | 
**personal_access_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.lansweeper_vulnerabilities_settings_config import LansweeperVulnerabilitiesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of LansweeperVulnerabilitiesSettingsConfig from a JSON string
lansweeper_vulnerabilities_settings_config_instance = LansweeperVulnerabilitiesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(LansweeperVulnerabilitiesSettingsConfig.to_json())

# convert the object into a dict
lansweeper_vulnerabilities_settings_config_dict = lansweeper_vulnerabilities_settings_config_instance.to_dict()
# create an instance of LansweeperVulnerabilitiesSettingsConfig from a dict
lansweeper_vulnerabilities_settings_config_from_dict = LansweeperVulnerabilitiesSettingsConfig.from_dict(lansweeper_vulnerabilities_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


