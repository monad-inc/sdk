

# BuildkiteAuditLogsSettingsConfig


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date (RFC3339) to start fetching data from. If not specified, syncing starts from the current time and no past records are backfilled. All syncs thereafter are incremental. |  [optional] |
|**orgSlug** | **String** | The URL slug of your Buildkite organizations |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |



