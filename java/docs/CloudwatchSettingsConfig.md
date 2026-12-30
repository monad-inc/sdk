

# CloudwatchSettingsConfig

AWS Cloudwatch settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. |  [optional] |
|**ingestionLagSeconds** | **Integer** | Hold-back window in seconds. Events whose producer timestamp is newer than (now - IngestionLagSeconds) are skipped this poll and emitted on a later one, once CloudWatch has had time to ingest any late-arriving peers at that timestamp. Sets a lower bound on end-to-end latency but eliminates cursor-jump data loss on late arrivals within the window. See the \&quot;Lag Time\&quot; section of the input&#39;s docs for how to size this. |  [optional] |
|**logGroupNamePrefix** | **String** | Value to filter log groups whose name starts with the provided prefix. |  [optional] |
|**region** | **String** | The AWS region where Cloudwatch is enabled. |  |
|**roleArn** | **String** | The ARN of the IAM role to assume for accessing Cloudwatch. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



