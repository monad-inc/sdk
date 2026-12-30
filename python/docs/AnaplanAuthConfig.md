# AnaplanAuthConfig

How the input authenticates with Anaplan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_type** | **str** |  | 
**basic** | [**AnaplanBasicAuthConfig**](AnaplanBasicAuthConfig.md) |  | [optional] 
**certificate** | [**AnaplanCertificateAuthConfig**](AnaplanCertificateAuthConfig.md) |  | [optional] 

## Example

```python
from monad.models.anaplan_auth_config import AnaplanAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnaplanAuthConfig from a JSON string
anaplan_auth_config_instance = AnaplanAuthConfig.from_json(json)
# print the JSON string representation of the object
print(AnaplanAuthConfig.to_json())

# convert the object into a dict
anaplan_auth_config_dict = anaplan_auth_config_instance.to_dict()
# create an instance of AnaplanAuthConfig from a dict
anaplan_auth_config_from_dict = AnaplanAuthConfig.from_dict(anaplan_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


