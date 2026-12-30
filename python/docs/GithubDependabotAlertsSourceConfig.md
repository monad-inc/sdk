# GithubDependabotAlertsSourceConfig

Scope for fetching alerts: enterprise, organization, or repository.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enterprise** | [**GithubDependabotAlertsSourceEnterprise**](GithubDependabotAlertsSourceEnterprise.md) |  | [optional] 
**organization** | [**GithubDependabotAlertsSourceOrg**](GithubDependabotAlertsSourceOrg.md) |  | [optional] 
**repository** | [**GithubDependabotAlertsSourceRepo**](GithubDependabotAlertsSourceRepo.md) |  | [optional] 
**source_type** | **str** |  | 

## Example

```python
from monad.models.github_dependabot_alerts_source_config import GithubDependabotAlertsSourceConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubDependabotAlertsSourceConfig from a JSON string
github_dependabot_alerts_source_config_instance = GithubDependabotAlertsSourceConfig.from_json(json)
# print the JSON string representation of the object
print(GithubDependabotAlertsSourceConfig.to_json())

# convert the object into a dict
github_dependabot_alerts_source_config_dict = github_dependabot_alerts_source_config_instance.to_dict()
# create an instance of GithubDependabotAlertsSourceConfig from a dict
github_dependabot_alerts_source_config_from_dict = GithubDependabotAlertsSourceConfig.from_dict(github_dependabot_alerts_source_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


