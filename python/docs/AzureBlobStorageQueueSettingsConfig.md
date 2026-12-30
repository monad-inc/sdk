# AzureBlobStorageQueueSettingsConfig

Azure Blob Storage Queue settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**compression** | **str** | Compression of the referenced blobs. | 
**format** | **str** | File format of the referenced blobs. | 
**key_filter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**queue_url** | **str** | Full URL of the Storage Queue that Event Grid delivers BlobCreated events to, e.g. https://mystorageaccount.queue.core.windows.net/blob-events. | 
**record_location** | **str** | Record location within each parsed blob. JSON only; empty &#x3D; whole record. | [optional] 
**tenant_id** | **str** | The Azure Entra ID tenant (directory) ID. | 
**use_synthetic_data** | **bool** | Generate synthetic data for testing, instead of connecting to a real data source. | [optional] 
**with_metadata** | **bool** | Whether to annotate each record with its source account/container/blob under &#x60;_monad_metadata&#x60;. | [optional] 

## Example

```python
from monad.models.azure_blob_storage_queue_settings_config import AzureBlobStorageQueueSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AzureBlobStorageQueueSettingsConfig from a JSON string
azure_blob_storage_queue_settings_config_instance = AzureBlobStorageQueueSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AzureBlobStorageQueueSettingsConfig.to_json())

# convert the object into a dict
azure_blob_storage_queue_settings_config_dict = azure_blob_storage_queue_settings_config_instance.to_dict()
# create an instance of AzureBlobStorageQueueSettingsConfig from a dict
azure_blob_storage_queue_settings_config_from_dict = AzureBlobStorageQueueSettingsConfig.from_dict(azure_blob_storage_queue_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


