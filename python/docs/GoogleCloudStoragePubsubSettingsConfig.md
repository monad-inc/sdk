# GoogleCloudStoragePubsubSettingsConfig

Google Cloud Storage via Pub/Sub settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compression** | **str** | Compression of the referenced objects. | 
**credentials_json** | [**ModelsSecret**](ModelsSecret.md) |  | 
**format** | **str** | File format of the referenced objects. | 
**key_filter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**project_id** | **str** | The GCP project ID that contains the Pub/Sub subscription. | 
**record_location** | **str** | Record location within each parsed object. JSON only; empty &#x3D; whole record. | [optional] 
**subscription** | **str** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. | 
**with_metadata** | **bool** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. | [optional] 

## Example

```python
from monad.models.google_cloud_storage_pubsub_settings_config import GoogleCloudStoragePubsubSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GoogleCloudStoragePubsubSettingsConfig from a JSON string
google_cloud_storage_pubsub_settings_config_instance = GoogleCloudStoragePubsubSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GoogleCloudStoragePubsubSettingsConfig.to_json())

# convert the object into a dict
google_cloud_storage_pubsub_settings_config_dict = google_cloud_storage_pubsub_settings_config_instance.to_dict()
# create an instance of GoogleCloudStoragePubsubSettingsConfig from a dict
google_cloud_storage_pubsub_settings_config_from_dict = GoogleCloudStoragePubsubSettingsConfig.from_dict(google_cloud_storage_pubsub_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


