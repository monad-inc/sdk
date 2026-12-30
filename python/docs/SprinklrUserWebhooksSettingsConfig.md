# SprinklrUserWebhooksSettingsConfig

Sprinklr User Webhooks settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pre_shared_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.sprinklr_user_webhooks_settings_config import SprinklrUserWebhooksSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SprinklrUserWebhooksSettingsConfig from a JSON string
sprinklr_user_webhooks_settings_config_instance = SprinklrUserWebhooksSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SprinklrUserWebhooksSettingsConfig.to_json())

# convert the object into a dict
sprinklr_user_webhooks_settings_config_dict = sprinklr_user_webhooks_settings_config_instance.to_dict()
# create an instance of SprinklrUserWebhooksSettingsConfig from a dict
sprinklr_user_webhooks_settings_config_from_dict = SprinklrUserWebhooksSettingsConfig.from_dict(sprinklr_user_webhooks_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


