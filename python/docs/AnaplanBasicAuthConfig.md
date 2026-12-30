# AnaplanBasicAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | **str** | Username (email) of the Anaplan user. | 

## Example

```python
from monad.models.anaplan_basic_auth_config import AnaplanBasicAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnaplanBasicAuthConfig from a JSON string
anaplan_basic_auth_config_instance = AnaplanBasicAuthConfig.from_json(json)
# print the JSON string representation of the object
print(AnaplanBasicAuthConfig.to_json())

# convert the object into a dict
anaplan_basic_auth_config_dict = anaplan_basic_auth_config_instance.to_dict()
# create an instance of AnaplanBasicAuthConfig from a dict
anaplan_basic_auth_config_from_dict = AnaplanBasicAuthConfig.from_dict(anaplan_basic_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


