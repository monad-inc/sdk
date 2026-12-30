

# GithubActionsWorkflowLogsSettingsConfig

GitHub Actions Workflow Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authConfig** | [**GithubActionsWorkflowLogsAuthConfig**](GithubActionsWorkflowLogsAuthConfig.md) |  |  [optional] |
|**backfillStartTime** | **String** | Date to start fetching log data from (RFC3339). Defaults to the current time on first sync. Captures runs whose updated_at is after this time, subject to MaxJobExecutionHours — runs whose duration exceeds that configured cap may be missed near the backfill boundary. Values older than 30 days are silently clipped to a 30-day lookback cap (a safety bound, tighter than GitHub&#39;s ~90-day log retention). |  [optional] |
|**maxJobExecutionHours** | **Integer** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. |  [optional] |
|**owner** | **String** | The owner of the repository (user or organization). |  |
|**repo** | **String** | The name of the repository. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



