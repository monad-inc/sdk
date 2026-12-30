# JiraSecretsConfig

Jira Users secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.jira_secrets_config import JiraSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JiraSecretsConfig from a JSON string
jira_secrets_config_instance = JiraSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(JiraSecretsConfig.to_json())

# convert the object into a dict
jira_secrets_config_dict = jira_secrets_config_instance.to_dict()
# create an instance of JiraSecretsConfig from a dict
jira_secrets_config_from_dict = JiraSecretsConfig.from_dict(jira_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


