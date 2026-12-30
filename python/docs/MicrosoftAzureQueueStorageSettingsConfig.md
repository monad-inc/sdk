# MicrosoftAzureQueueStorageSettingsConfig

Azure Queue Storage settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). | [optional] 
**decode_base64_messages** | **bool** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. | [optional] 
**queue_name** | **str** | Queue name to consume from. | [optional] 
**tenant_id** | **str** | The Azure Entra ID tenant (directory) ID. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic data for testing, instead of connecting to a real data source. | [optional] 
**visibility_timeout_seconds** | **int** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. | [optional] 

## Example

```python
from monad.models.microsoft_azure_queue_storage_settings_config import MicrosoftAzureQueueStorageSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftAzureQueueStorageSettingsConfig from a JSON string
microsoft_azure_queue_storage_settings_config_instance = MicrosoftAzureQueueStorageSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MicrosoftAzureQueueStorageSettingsConfig.to_json())

# convert the object into a dict
microsoft_azure_queue_storage_settings_config_dict = microsoft_azure_queue_storage_settings_config_instance.to_dict()
# create an instance of MicrosoftAzureQueueStorageSettingsConfig from a dict
microsoft_azure_queue_storage_settings_config_from_dict = MicrosoftAzureQueueStorageSettingsConfig.from_dict(microsoft_azure_queue_storage_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


