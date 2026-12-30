# OpenaiChatCompletionsSettingsConfig

OpenAI Chat Completions settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**model** | **str** | Filter completions by model (e.g. gpt-4o). Leave empty to fetch all models. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.openai_chat_completions_settings_config import OpenaiChatCompletionsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiChatCompletionsSettingsConfig from a JSON string
openai_chat_completions_settings_config_instance = OpenaiChatCompletionsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OpenaiChatCompletionsSettingsConfig.to_json())

# convert the object into a dict
openai_chat_completions_settings_config_dict = openai_chat_completions_settings_config_instance.to_dict()
# create an instance of OpenaiChatCompletionsSettingsConfig from a dict
openai_chat_completions_settings_config_from_dict = OpenaiChatCompletionsSettingsConfig.from_dict(openai_chat_completions_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


