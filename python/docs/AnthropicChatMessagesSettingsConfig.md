# AnthropicChatMessagesSettingsConfig

Anthropic Chats settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** |  | [optional] 
**organization_ids** | **List[str]** |  | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.anthropic_chat_messages_settings_config import AnthropicChatMessagesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicChatMessagesSettingsConfig from a JSON string
anthropic_chat_messages_settings_config_instance = AnthropicChatMessagesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicChatMessagesSettingsConfig.to_json())

# convert the object into a dict
anthropic_chat_messages_settings_config_dict = anthropic_chat_messages_settings_config_instance.to_dict()
# create an instance of AnthropicChatMessagesSettingsConfig from a dict
anthropic_chat_messages_settings_config_from_dict = AnthropicChatMessagesSettingsConfig.from_dict(anthropic_chat_messages_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


