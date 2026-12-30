# AnaplanCertificateAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.anaplan_certificate_auth_config import AnaplanCertificateAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnaplanCertificateAuthConfig from a JSON string
anaplan_certificate_auth_config_instance = AnaplanCertificateAuthConfig.from_json(json)
# print the JSON string representation of the object
print(AnaplanCertificateAuthConfig.to_json())

# convert the object into a dict
anaplan_certificate_auth_config_dict = anaplan_certificate_auth_config_instance.to_dict()
# create an instance of AnaplanCertificateAuthConfig from a dict
anaplan_certificate_auth_config_from_dict = AnaplanCertificateAuthConfig.from_dict(anaplan_certificate_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


