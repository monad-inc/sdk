# WorkatoSecretsConfig

Workato Audit Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.workato_secrets_config import WorkatoSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WorkatoSecretsConfig from a JSON string
workato_secrets_config_instance = WorkatoSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(WorkatoSecretsConfig.to_json())

# convert the object into a dict
workato_secrets_config_dict = workato_secrets_config_instance.to_dict()
# create an instance of WorkatoSecretsConfig from a dict
workato_secrets_config_from_dict = WorkatoSecretsConfig.from_dict(workato_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


