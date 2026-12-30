

# TailscaleNetworkFlowLogsSettingsConfig

Tailscale Network Flow Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from, up to a maximum lookback of 30 days (Tailscale&#39;s retention limit); older values are clamped to 30 days ago. If not specified, no past records are fetched and syncing starts from the current time. All syncs thereafter are incremental. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**tailnetId** | **String** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



