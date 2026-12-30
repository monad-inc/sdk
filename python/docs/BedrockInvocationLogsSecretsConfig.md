# BedrockInvocationLogsSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.bedrock_invocation_logs_secrets_config import BedrockInvocationLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of BedrockInvocationLogsSecretsConfig from a JSON string
bedrock_invocation_logs_secrets_config_instance = BedrockInvocationLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(BedrockInvocationLogsSecretsConfig.to_json())

# convert the object into a dict
bedrock_invocation_logs_secrets_config_dict = bedrock_invocation_logs_secrets_config_instance.to_dict()
# create an instance of BedrockInvocationLogsSecretsConfig from a dict
bedrock_invocation_logs_secrets_config_from_dict = BedrockInvocationLogsSecretsConfig.from_dict(bedrock_invocation_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


