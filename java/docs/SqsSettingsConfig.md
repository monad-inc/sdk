

# SqsSettingsConfig

AWS SQS settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**queueUrl** | **String** | The URL of the SQS queue to poll for messages. |  [optional] |
|**region** | **String** | The AWS region where the SQS queue is located. |  [optional] |
|**roleArn** | **String** | The ARN of the IAM role to assume for accessing the SQS queue. |  [optional] |
|**useFips** | **Boolean** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). |  [optional] |



