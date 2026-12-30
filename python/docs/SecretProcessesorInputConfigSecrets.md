# SecretProcessesorInputConfigSecrets


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**oauth_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**auth_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**compliance_access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**key_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**access_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**integration_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**access_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**tenant_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**application_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**application_key_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**credentials_json** | [**ModelsSecret**](ModelsSecret.md) |  | 
**enterprise_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | [**ModelsSecret**](ModelsSecret.md) |  | 
**personal_auth_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**aws_access_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**aws_secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rsa_private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**api_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**personal_access_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**harvest_api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**monad_api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**public_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**github_app_private_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**refresh_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**bearer_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**user_oauth_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**identity_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**twilio_account_sid** | [**ModelsSecret**](ModelsSecret.md) |  | 
**twilio_auth_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**verification_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**customer_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**domain** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**api_key_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**api_key_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**consumer_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**consumer_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.secret_processesor_input_config_secrets import SecretProcessesorInputConfigSecrets

# TODO update the JSON string below
json = "{}"
# create an instance of SecretProcessesorInputConfigSecrets from a JSON string
secret_processesor_input_config_secrets_instance = SecretProcessesorInputConfigSecrets.from_json(json)
# print the JSON string representation of the object
print(SecretProcessesorInputConfigSecrets.to_json())

# convert the object into a dict
secret_processesor_input_config_secrets_dict = secret_processesor_input_config_secrets_instance.to_dict()
# create an instance of SecretProcessesorInputConfigSecrets from a dict
secret_processesor_input_config_secrets_from_dict = SecretProcessesorInputConfigSecrets.from_dict(secret_processesor_input_config_secrets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


