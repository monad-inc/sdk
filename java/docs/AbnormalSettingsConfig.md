

# AbnormalSettingsConfig

Abnormal Security input settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. |  [optional] |
|**baseUrl** | **String** | API base URL for the Abnormal Security tenant (e.g. https://api.abnormalplatform.com). The exact host depends on the tenant&#39;s region — find it in the Abnormal portal under Settings → Integrations → REST API. Do not include the /v1 version prefix. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



