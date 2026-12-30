

# TailscaleAuditLogsSettingsConfig

Tailscale Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Backfill start time in RFC3339 format (optional). If not provided, starts from 90 days ago (API limit). |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**tailnetId** | **String** | Your Tailnet ID. Find it in the Tailscale admin console under Settings &gt; General. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



