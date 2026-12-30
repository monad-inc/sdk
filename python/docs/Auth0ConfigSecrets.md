# Auth0ConfigSecrets

Secrets for Auth0 Log Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.auth0_config_secrets import Auth0ConfigSecrets

# TODO update the JSON string below
json = "{}"
# create an instance of Auth0ConfigSecrets from a JSON string
auth0_config_secrets_instance = Auth0ConfigSecrets.from_json(json)
# print the JSON string representation of the object
print(Auth0ConfigSecrets.to_json())

# convert the object into a dict
auth0_config_secrets_dict = auth0_config_secrets_instance.to_dict()
# create an instance of Auth0ConfigSecrets from a dict
auth0_config_secrets_from_dict = Auth0ConfigSecrets.from_dict(auth0_config_secrets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


