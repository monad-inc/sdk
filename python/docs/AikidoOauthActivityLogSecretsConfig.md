# AikidoOauthActivityLogSecretsConfig

Aikido Activity Log (OAuth) secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**oauth_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.aikido_oauth_activity_log_secrets_config import AikidoOauthActivityLogSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoOauthActivityLogSecretsConfig from a JSON string
aikido_oauth_activity_log_secrets_config_instance = AikidoOauthActivityLogSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoOauthActivityLogSecretsConfig.to_json())

# convert the object into a dict
aikido_oauth_activity_log_secrets_config_dict = aikido_oauth_activity_log_secrets_config_instance.to_dict()
# create an instance of AikidoOauthActivityLogSecretsConfig from a dict
aikido_oauth_activity_log_secrets_config_from_dict = AikidoOauthActivityLogSecretsConfig.from_dict(aikido_oauth_activity_log_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


