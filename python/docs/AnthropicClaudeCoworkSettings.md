# AnthropicClaudeCoworkSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.anthropic_claude_cowork_settings import AnthropicClaudeCoworkSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicClaudeCoworkSettings from a JSON string
anthropic_claude_cowork_settings_instance = AnthropicClaudeCoworkSettings.from_json(json)
# print the JSON string representation of the object
print(AnthropicClaudeCoworkSettings.to_json())

# convert the object into a dict
anthropic_claude_cowork_settings_dict = anthropic_claude_cowork_settings_instance.to_dict()
# create an instance of AnthropicClaudeCoworkSettings from a dict
anthropic_claude_cowork_settings_from_dict = AnthropicClaudeCoworkSettings.from_dict(anthropic_claude_cowork_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


