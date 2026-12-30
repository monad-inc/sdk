

# CloudsmithAuditLogsSettingsConfig

Cloudsmith Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from (RFC3339 format, e.g., \&quot;2024-01-01T00:00:00Z\&quot;). If not specified, all available audit logs are fetched on the first sync. |  [optional] |
|**organization** | **String** | The Cloudsmith organization slug (e.g., \&quot;my-org\&quot;). This is found in your Cloudsmith organization URL. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



