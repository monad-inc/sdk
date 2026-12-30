

# CloudflareDnsRecordsSettingsConfig

Cloudflare DNS Records settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cron** | **String** | Cron expression for scheduling the input |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**zoneIds** | **List&lt;String&gt;** | Optional list of specific zone IDs to fetch DNS records from. If empty, fetches from all zones. |  [optional] |



