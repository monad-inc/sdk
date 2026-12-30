# GithubDependabotAlertsSourceOrg


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization** | **str** | Organization name (required when source&#x3D;organization). | [optional] 

## Example

```python
from monad.models.github_dependabot_alerts_source_org import GithubDependabotAlertsSourceOrg

# TODO update the JSON string below
json = "{}"
# create an instance of GithubDependabotAlertsSourceOrg from a JSON string
github_dependabot_alerts_source_org_instance = GithubDependabotAlertsSourceOrg.from_json(json)
# print the JSON string representation of the object
print(GithubDependabotAlertsSourceOrg.to_json())

# convert the object into a dict
github_dependabot_alerts_source_org_dict = github_dependabot_alerts_source_org_instance.to_dict()
# create an instance of GithubDependabotAlertsSourceOrg from a dict
github_dependabot_alerts_source_org_from_dict = GithubDependabotAlertsSourceOrg.from_dict(github_dependabot_alerts_source_org_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


