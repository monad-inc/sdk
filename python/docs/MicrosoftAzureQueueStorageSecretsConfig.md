# MicrosoftAzureQueueStorageSecretsConfig

Azure Queue Storage secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.microsoft_azure_queue_storage_secrets_config import MicrosoftAzureQueueStorageSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftAzureQueueStorageSecretsConfig from a JSON string
microsoft_azure_queue_storage_secrets_config_instance = MicrosoftAzureQueueStorageSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(MicrosoftAzureQueueStorageSecretsConfig.to_json())

# convert the object into a dict
microsoft_azure_queue_storage_secrets_config_dict = microsoft_azure_queue_storage_secrets_config_instance.to_dict()
# create an instance of MicrosoftAzureQueueStorageSecretsConfig from a dict
microsoft_azure_queue_storage_secrets_config_from_dict = MicrosoftAzureQueueStorageSecretsConfig.from_dict(microsoft_azure_queue_storage_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


