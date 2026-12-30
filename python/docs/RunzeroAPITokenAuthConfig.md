# RunzeroAPITokenAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.runzero_api_token_auth_config import RunzeroAPITokenAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RunzeroAPITokenAuthConfig from a JSON string
runzero_api_token_auth_config_instance = RunzeroAPITokenAuthConfig.from_json(json)
# print the JSON string representation of the object
print(RunzeroAPITokenAuthConfig.to_json())

# convert the object into a dict
runzero_api_token_auth_config_dict = runzero_api_token_auth_config_instance.to_dict()
# create an instance of RunzeroAPITokenAuthConfig from a dict
runzero_api_token_auth_config_from_dict = RunzeroAPITokenAuthConfig.from_dict(runzero_api_token_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


