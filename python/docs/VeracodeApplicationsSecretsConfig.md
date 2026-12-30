# VeracodeApplicationsSecretsConfig

Veracode applications secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**api_key_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.veracode_applications_secrets_config import VeracodeApplicationsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of VeracodeApplicationsSecretsConfig from a JSON string
veracode_applications_secrets_config_instance = VeracodeApplicationsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(VeracodeApplicationsSecretsConfig.to_json())

# convert the object into a dict
veracode_applications_secrets_config_dict = veracode_applications_secrets_config_instance.to_dict()
# create an instance of VeracodeApplicationsSecretsConfig from a dict
veracode_applications_secrets_config_from_dict = VeracodeApplicationsSecretsConfig.from_dict(veracode_applications_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


