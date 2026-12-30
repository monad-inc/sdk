

# JobrunrSettingsConfig

JobRunr Pro input settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. |  [optional] |
|**baseUrl** | **String** | Base URL of the self-hosted JobRunr Pro dashboard (e.g. https://jobrunr.example.com). |  |
|**password** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**username** | **String** | HTTP Basic Auth username for the JobRunr Pro dashboard. |  |



