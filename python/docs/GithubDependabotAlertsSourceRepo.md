# GithubDependabotAlertsSourceRepo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | **str** | Repository owner login (required when source&#x3D;repository). | 
**repository** | **str** | Repository name (required when source&#x3D;repository). | 

## Example

```python
from monad.models.github_dependabot_alerts_source_repo import GithubDependabotAlertsSourceRepo

# TODO update the JSON string below
json = "{}"
# create an instance of GithubDependabotAlertsSourceRepo from a JSON string
github_dependabot_alerts_source_repo_instance = GithubDependabotAlertsSourceRepo.from_json(json)
# print the JSON string representation of the object
print(GithubDependabotAlertsSourceRepo.to_json())

# convert the object into a dict
github_dependabot_alerts_source_repo_dict = github_dependabot_alerts_source_repo_instance.to_dict()
# create an instance of GithubDependabotAlertsSourceRepo from a dict
github_dependabot_alerts_source_repo_from_dict = GithubDependabotAlertsSourceRepo.from_dict(github_dependabot_alerts_source_repo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


