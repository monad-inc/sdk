# OktaSecretsConfig

Okta secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**key_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**rsa_private_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.okta_secrets_config import OktaSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OktaSecretsConfig from a JSON string
okta_secrets_config_instance = OktaSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(OktaSecretsConfig.to_json())

# convert the object into a dict
okta_secrets_config_dict = okta_secrets_config_instance.to_dict()
# create an instance of OktaSecretsConfig from a dict
okta_secrets_config_from_dict = OktaSecretsConfig.from_dict(okta_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


