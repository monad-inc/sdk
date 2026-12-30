# GithubAdvisoryDbSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repo_path** | **str** |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.github_advisory_db_settings_config import GithubAdvisoryDbSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubAdvisoryDbSettingsConfig from a JSON string
github_advisory_db_settings_config_instance = GithubAdvisoryDbSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GithubAdvisoryDbSettingsConfig.to_json())

# convert the object into a dict
github_advisory_db_settings_config_dict = github_advisory_db_settings_config_instance.to_dict()
# create an instance of GithubAdvisoryDbSettingsConfig from a dict
github_advisory_db_settings_config_from_dict = GithubAdvisoryDbSettingsConfig.from_dict(github_advisory_db_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


