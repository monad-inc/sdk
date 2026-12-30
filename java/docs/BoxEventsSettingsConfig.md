

# BoxEventsSettingsConfig

Box Events secrets

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**eventType** | **List&lt;String&gt;** | A list of event types to filter by. |  [optional] |
|**importHistoricalData** | **Boolean** | On the first sync, also import up to 14 days of historical events (Box&#39;s streaming retention limit). Off by default, and existing pipelines running are not affected. For older data, use Box Reports: https://docs.box.com/en/box-admin-tools/reporting-and-insights/using-reports. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



