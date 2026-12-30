# AnthropicClaudeCodeSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.anthropic_claude_code_settings import AnthropicClaudeCodeSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicClaudeCodeSettings from a JSON string
anthropic_claude_code_settings_instance = AnthropicClaudeCodeSettings.from_json(json)
# print the JSON string representation of the object
print(AnthropicClaudeCodeSettings.to_json())

# convert the object into a dict
anthropic_claude_code_settings_dict = anthropic_claude_code_settings_instance.to_dict()
# create an instance of AnthropicClaudeCodeSettings from a dict
anthropic_claude_code_settings_from_dict = AnthropicClaudeCodeSettings.from_dict(anthropic_claude_code_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


