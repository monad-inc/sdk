# WorkivaActivityLogsSecretsConfig

Workiva Activity Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.workiva_activity_logs_secrets_config import WorkivaActivityLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WorkivaActivityLogsSecretsConfig from a JSON string
workiva_activity_logs_secrets_config_instance = WorkivaActivityLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(WorkivaActivityLogsSecretsConfig.to_json())

# convert the object into a dict
workiva_activity_logs_secrets_config_dict = workiva_activity_logs_secrets_config_instance.to_dict()
# create an instance of WorkivaActivityLogsSecretsConfig from a dict
workiva_activity_logs_secrets_config_from_dict = WorkivaActivityLogsSecretsConfig.from_dict(workiva_activity_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


