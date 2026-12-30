# PaloAltoCloudsecuritySecretsConfig

Palo Alto Cloud Security Alerts secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.palo_alto_cloudsecurity_secrets_config import PaloAltoCloudsecuritySecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PaloAltoCloudsecuritySecretsConfig from a JSON string
palo_alto_cloudsecurity_secrets_config_instance = PaloAltoCloudsecuritySecretsConfig.from_json(json)
# print the JSON string representation of the object
print(PaloAltoCloudsecuritySecretsConfig.to_json())

# convert the object into a dict
palo_alto_cloudsecurity_secrets_config_dict = palo_alto_cloudsecurity_secrets_config_instance.to_dict()
# create an instance of PaloAltoCloudsecuritySecretsConfig from a dict
palo_alto_cloudsecurity_secrets_config_from_dict = PaloAltoCloudsecuritySecretsConfig.from_dict(palo_alto_cloudsecurity_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


