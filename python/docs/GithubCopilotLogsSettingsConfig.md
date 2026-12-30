# GithubCopilotLogsSettingsConfig

GitHub Copilot logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actions** | **List[str]** | Filter by specific actions. Use wildcards for broader matches (e.g., repo.*) | [optional] 
**actor** | **str** | Filter by the username that initiated the action | [optional] 
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**bot_actions_only** | **bool** | When true, only return events initiated by the Copilot bot (actor:Copilot). When false, return all Copilot events regardless of actor. | [optional] 
**country** | **str** | Filter by actor&#39;s country code (e.g., US) | [optional] 
**enterprise** | **str** | Your GitHub enterprise slug or ID | [optional] 
**include** | **str** | Event types to include. web: Gets all web (non-git) events. git: Gets git events. all: Gets both. | [optional] 
**organization** | **str** | Filter by organization name | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**repository** | **str** | Filter by repository (format: org-name/repo-name) | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user** | **str** | Filter by the username that was affected by the action | [optional] 

## Example

```python
from monad.models.github_copilot_logs_settings_config import GithubCopilotLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubCopilotLogsSettingsConfig from a JSON string
github_copilot_logs_settings_config_instance = GithubCopilotLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GithubCopilotLogsSettingsConfig.to_json())

# convert the object into a dict
github_copilot_logs_settings_config_dict = github_copilot_logs_settings_config_instance.to_dict()
# create an instance of GithubCopilotLogsSettingsConfig from a dict
github_copilot_logs_settings_config_from_dict = GithubCopilotLogsSettingsConfig.from_dict(github_copilot_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


