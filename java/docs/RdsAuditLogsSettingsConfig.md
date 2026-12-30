

# RdsAuditLogsSettingsConfig

AWS RDS Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, fetches from the beginning of available logs. |  [optional] |
|**dbInstanceIdentifier** | **String** | Identifier of a specific RDS DB instance to scope ingestion. |  |
|**region** | **String** | The AWS region where the RDS instances are deployed. |  |
|**roleArn** | **String** | The ARN of the IAM role to assume for accessing RDS and CloudWatch Logs. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



