# GithubDependabotAlertsSourceEnterprise


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enterprise** | **str** | Enterprise slug (required when source&#x3D;enterprise). | [optional] 

## Example

```python
from monad.models.github_dependabot_alerts_source_enterprise import GithubDependabotAlertsSourceEnterprise

# TODO update the JSON string below
json = "{}"
# create an instance of GithubDependabotAlertsSourceEnterprise from a JSON string
github_dependabot_alerts_source_enterprise_instance = GithubDependabotAlertsSourceEnterprise.from_json(json)
# print the JSON string representation of the object
print(GithubDependabotAlertsSourceEnterprise.to_json())

# convert the object into a dict
github_dependabot_alerts_source_enterprise_dict = github_dependabot_alerts_source_enterprise_instance.to_dict()
# create an instance of GithubDependabotAlertsSourceEnterprise from a dict
github_dependabot_alerts_source_enterprise_from_dict = GithubDependabotAlertsSourceEnterprise.from_dict(github_dependabot_alerts_source_enterprise_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


