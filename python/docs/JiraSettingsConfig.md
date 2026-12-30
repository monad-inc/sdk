# JiraSettingsConfig

Jira Users settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron expression for scheduling the input | 
**domain** | **str** | This is the unique subdomain of your Jira instance. If your Jira URL is &#39;acme.atlassian.net&#39;, then &#39;acme&#39; is the domain name. | 
**email** | **str** | The email address associated with your Atlassian account used to access Jira | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.jira_settings_config import JiraSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JiraSettingsConfig from a JSON string
jira_settings_config_instance = JiraSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(JiraSettingsConfig.to_json())

# convert the object into a dict
jira_settings_config_dict = jira_settings_config_instance.to_dict()
# create an instance of JiraSettingsConfig from a dict
jira_settings_config_from_dict = JiraSettingsConfig.from_dict(jira_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


