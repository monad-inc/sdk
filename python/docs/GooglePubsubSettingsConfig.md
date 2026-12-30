# GooglePubsubSettingsConfig

Google Cloud Pub/Sub settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **str** | The GCP project ID that contains the Pub/Sub subscription. | [optional] 
**subscription_id** | **str** | The Pub/Sub subscription name to pull messages from. | [optional] 

## Example

```python
from monad.models.google_pubsub_settings_config import GooglePubsubSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePubsubSettingsConfig from a JSON string
google_pubsub_settings_config_instance = GooglePubsubSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GooglePubsubSettingsConfig.to_json())

# convert the object into a dict
google_pubsub_settings_config_dict = google_pubsub_settings_config_instance.to_dict()
# create an instance of GooglePubsubSettingsConfig from a dict
google_pubsub_settings_config_from_dict = GooglePubsubSettingsConfig.from_dict(google_pubsub_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


