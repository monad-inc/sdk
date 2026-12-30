# AikidoIssuesSettingsConfig

Aikido Issues settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | OAuth2 Client ID for API authentication. | [optional] 
**cron** | **str** | Cron expression for scheduling the input. | [optional] 
**filter_code_repo_id** | **str** | Filter issues to only those belonging to a given code repo. | [optional] 
**filter_container_repo_id** | **str** | Filter issues to only those belonging to a given container repo. | [optional] 
**filter_issue_type** | **str** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. | [optional] 
**filter_language** | **str** | Filter issues by programming language, e.g. JS, GO, PY. | [optional] 
**filter_severity** | **str** | Filter issues by severity. Allowed values: critical, high, medium, low. | [optional] 
**filter_status** | **str** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.aikido_issues_settings_config import AikidoIssuesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoIssuesSettingsConfig from a JSON string
aikido_issues_settings_config_instance = AikidoIssuesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoIssuesSettingsConfig.to_json())

# convert the object into a dict
aikido_issues_settings_config_dict = aikido_issues_settings_config_instance.to_dict()
# create an instance of AikidoIssuesSettingsConfig from a dict
aikido_issues_settings_config_from_dict = AikidoIssuesSettingsConfig.from_dict(aikido_issues_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


