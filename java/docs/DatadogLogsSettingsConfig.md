

# DatadogLogsSettingsConfig

Datadog Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**applicationKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from (RFC 3339). |  [optional] |
|**indexes** | **List&lt;String&gt;** | Log indexes to search; empty searches all indexes. |  [optional] |
|**query** | **String** | Log search query; empty matches all logs. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**site** | [**SiteEnum**](#SiteEnum) | Datadog site the organization is hosted on. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: SiteEnum

| Name | Value |
|---- | -----|
| DATADOGHQ_COM | &quot;datadoghq.com&quot; |
| US3_DATADOGHQ_COM | &quot;us3.datadoghq.com&quot; |
| US5_DATADOGHQ_COM | &quot;us5.datadoghq.com&quot; |
| DATADOGHQ_EU | &quot;datadoghq.eu&quot; |
| AP1_DATADOGHQ_COM | &quot;ap1.datadoghq.com&quot; |
| AP2_DATADOGHQ_COM | &quot;ap2.datadoghq.com&quot; |
| DDOG_GOV_COM | &quot;ddog-gov.com&quot; |



