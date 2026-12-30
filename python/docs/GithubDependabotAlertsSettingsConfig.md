# GithubDependabotAlertsSettingsConfig

GitHub Dependabot Alerts settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron expression for scheduling the input. | [optional] 
**personal_access_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**severity** | **List[str]** | Filter alerts by severity. | [optional] 
**source** | [**GithubDependabotAlertsSourceConfig**](GithubDependabotAlertsSourceConfig.md) |  | [optional] 
**state** | **List[str]** | Filter alerts by state. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.github_dependabot_alerts_settings_config import GithubDependabotAlertsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubDependabotAlertsSettingsConfig from a JSON string
github_dependabot_alerts_settings_config_instance = GithubDependabotAlertsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GithubDependabotAlertsSettingsConfig.to_json())

# convert the object into a dict
github_dependabot_alerts_settings_config_dict = github_dependabot_alerts_settings_config_instance.to_dict()
# create an instance of GithubDependabotAlertsSettingsConfig from a dict
github_dependabot_alerts_settings_config_from_dict = GithubDependabotAlertsSettingsConfig.from_dict(github_dependabot_alerts_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


