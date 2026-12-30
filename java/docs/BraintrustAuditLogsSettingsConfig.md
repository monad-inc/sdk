

# BraintrustAuditLogsSettingsConfig

Braintrust Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, syncing begins from the first poll going forward. |  [optional] |
|**baseUrl** | **String** | Base URL of the Braintrust API. Defaults to the US region if left blank. |  [optional] |
|**organizationId** | **String** | Braintrust organization ID (UUID). |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



