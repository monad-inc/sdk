# BedrockInvocationLogsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** |  | [optional] 
**ingestion_lag_seconds** | **int** |  | [optional] 
**log_group_name** | **str** |  | [optional] 
**region** | **str** |  | 
**role_arn** | **str** |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.bedrock_invocation_logs_settings_config import BedrockInvocationLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of BedrockInvocationLogsSettingsConfig from a JSON string
bedrock_invocation_logs_settings_config_instance = BedrockInvocationLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(BedrockInvocationLogsSettingsConfig.to_json())

# convert the object into a dict
bedrock_invocation_logs_settings_config_dict = bedrock_invocation_logs_settings_config_instance.to_dict()
# create an instance of BedrockInvocationLogsSettingsConfig from a dict
bedrock_invocation_logs_settings_config_from_dict = BedrockInvocationLogsSettingsConfig.from_dict(bedrock_invocation_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


