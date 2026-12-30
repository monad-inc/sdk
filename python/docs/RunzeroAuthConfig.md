# RunzeroAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**RunzeroAPITokenAuthConfig**](RunzeroAPITokenAuthConfig.md) |  | [optional] 
**auth_type** | **str** |  | 
**oauth2** | [**RunzeroOAuth2AuthConfig**](RunzeroOAuth2AuthConfig.md) |  | [optional] 

## Example

```python
from monad.models.runzero_auth_config import RunzeroAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RunzeroAuthConfig from a JSON string
runzero_auth_config_instance = RunzeroAuthConfig.from_json(json)
# print the JSON string representation of the object
print(RunzeroAuthConfig.to_json())

# convert the object into a dict
runzero_auth_config_dict = runzero_auth_config_instance.to_dict()
# create an instance of RunzeroAuthConfig from a dict
runzero_auth_config_from_dict = RunzeroAuthConfig.from_dict(runzero_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


