# AwsSqsS3BedrockInvocationLogsSettingsConfig

AWS SQS S3 Bedrock invocation logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disable_body_inlining** | **bool** | Off by default so a zero value inlines bodies. | [optional] 
**max_inline_body_bytes** | **int** | 0 means defaultMaxInlineBodyBytes. | [optional] 
**queue_url** | **str** |  | 
**region** | **str** |  | 
**role_arn** | **str** |  | [optional] 
**use_fips** | **bool** |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 
**uses_sns** | **bool** |  | [optional] 
**with_metadata** | **bool** |  | [optional] 

## Example

```python
from monad.models.aws_sqs_s3_bedrock_invocation_logs_settings_config import AwsSqsS3BedrockInvocationLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AwsSqsS3BedrockInvocationLogsSettingsConfig from a JSON string
aws_sqs_s3_bedrock_invocation_logs_settings_config_instance = AwsSqsS3BedrockInvocationLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AwsSqsS3BedrockInvocationLogsSettingsConfig.to_json())

# convert the object into a dict
aws_sqs_s3_bedrock_invocation_logs_settings_config_dict = aws_sqs_s3_bedrock_invocation_logs_settings_config_instance.to_dict()
# create an instance of AwsSqsS3BedrockInvocationLogsSettingsConfig from a dict
aws_sqs_s3_bedrock_invocation_logs_settings_config_from_dict = AwsSqsS3BedrockInvocationLogsSettingsConfig.from_dict(aws_sqs_s3_bedrock_invocation_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


