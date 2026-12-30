# RunzeroOAuth2AuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.runzero_o_auth2_auth_config import RunzeroOAuth2AuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RunzeroOAuth2AuthConfig from a JSON string
runzero_o_auth2_auth_config_instance = RunzeroOAuth2AuthConfig.from_json(json)
# print the JSON string representation of the object
print(RunzeroOAuth2AuthConfig.to_json())

# convert the object into a dict
runzero_o_auth2_auth_config_dict = runzero_o_auth2_auth_config_instance.to_dict()
# create an instance of RunzeroOAuth2AuthConfig from a dict
runzero_o_auth2_auth_config_from_dict = RunzeroOAuth2AuthConfig.from_dict(runzero_o_auth2_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


