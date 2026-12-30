

# OpenaiComplianceLogsSettingsConfig


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from. Defaults to the current time; log files are retained for 30 days. |  [optional] |
|**cron** | **String** | Optional cron schedule to control polling cadence. Blank keeps the default continuous polling. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**source** | [**OpenaiComplianceLogsSourceConfig**](OpenaiComplianceLogsSourceConfig.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



