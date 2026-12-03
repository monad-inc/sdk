# GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig

AuthConfig downloads logs; needs actions:read on the scoped repos.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**github_app** | [**CommonGitHubAppVariant**](CommonGitHubAppVariant.md) |  | [optional] 
**personal_access_token** | [**CommonPersonalAccessTokenVariant**](CommonPersonalAccessTokenVariant.md) |  | [optional] 
**type** | **str** |  | 

## Example

```python
from monad.models.github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config import GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig from a JSON string
github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config_instance = GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.from_json(json)
# print the JSON string representation of the object
print(GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.to_json())

# convert the object into a dict
github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config_dict = github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config_instance.to_dict()
# create an instance of GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig from a dict
github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config_from_dict = GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.from_dict(github_com_monad_inc_inputs_pkg_inputs_github_common_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


