# GooglePubsubSecretsConfig

Google Cloud Pub/Sub secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credentials_json** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.google_pubsub_secrets_config import GooglePubsubSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePubsubSecretsConfig from a JSON string
google_pubsub_secrets_config_instance = GooglePubsubSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(GooglePubsubSecretsConfig.to_json())

# convert the object into a dict
google_pubsub_secrets_config_dict = google_pubsub_secrets_config_instance.to_dict()
# create an instance of GooglePubsubSecretsConfig from a dict
google_pubsub_secrets_config_from_dict = GooglePubsubSecretsConfig.from_dict(google_pubsub_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


