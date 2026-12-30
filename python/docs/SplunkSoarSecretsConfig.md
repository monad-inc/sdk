# SplunkSoarSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.splunk_soar_secrets_config import SplunkSoarSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkSoarSecretsConfig from a JSON string
splunk_soar_secrets_config_instance = SplunkSoarSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkSoarSecretsConfig.to_json())

# convert the object into a dict
splunk_soar_secrets_config_dict = splunk_soar_secrets_config_instance.to_dict()
# create an instance of SplunkSoarSecretsConfig from a dict
splunk_soar_secrets_config_from_dict = SplunkSoarSecretsConfig.from_dict(splunk_soar_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


