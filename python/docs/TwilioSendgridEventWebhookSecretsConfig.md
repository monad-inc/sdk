# TwilioSendgridEventWebhookSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verification_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.twilio_sendgrid_event_webhook_secrets_config import TwilioSendgridEventWebhookSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TwilioSendgridEventWebhookSecretsConfig from a JSON string
twilio_sendgrid_event_webhook_secrets_config_instance = TwilioSendgridEventWebhookSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(TwilioSendgridEventWebhookSecretsConfig.to_json())

# convert the object into a dict
twilio_sendgrid_event_webhook_secrets_config_dict = twilio_sendgrid_event_webhook_secrets_config_instance.to_dict()
# create an instance of TwilioSendgridEventWebhookSecretsConfig from a dict
twilio_sendgrid_event_webhook_secrets_config_from_dict = TwilioSendgridEventWebhookSecretsConfig.from_dict(twilio_sendgrid_event_webhook_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


