

# CrowdstrikeFdrSettingsConfig

Crowdstrike Falcon Data Replicator settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**awsQueueUrl** | **String** | AWS SQS queue URL provided to you by the CrowdStrike Falcon console |  |
|**awsRegionName** | **String** | Name of the region where the queue resides |  |
|**awsS3Url** | **String** | The URL of the S3 bucket |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**visibilityTimeout** | **Integer** | Time in seconds before a message is returned back to the SQS queue |  [optional] |
|**withMetadata** | **Boolean** | Include the originating S3 object&#39;s bucket and path in each record. |  [optional] |



