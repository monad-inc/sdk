

# CursorAuditLogsSettingsConfig

Cursor Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, syncing starts from now (no past records fetched); subsequent syncs are incremental. Matches the shared DefaultBackfillTimeFieldMeta contract. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



