# SqsSettingsConfig

AWS SQS settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queue_url** | **str** | The URL of the SQS queue to poll for messages. | [optional] 
**region** | **str** | The AWS region where the SQS queue is located. | [optional] 
**role_arn** | **str** | The ARN of the IAM role to assume for accessing the SQS queue. | [optional] 
**use_fips** | **bool** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). | [optional] 

## Example

```python
from monad.models.sqs_settings_config import SqsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SqsSettingsConfig from a JSON string
sqs_settings_config_instance = SqsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SqsSettingsConfig.to_json())

# convert the object into a dict
sqs_settings_config_dict = sqs_settings_config_instance.to_dict()
# create an instance of SqsSettingsConfig from a dict
sqs_settings_config_from_dict = SqsSettingsConfig.from_dict(sqs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


