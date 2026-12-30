

# WorkatoSettingsConfig

Workato Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Start time for backfilling data. If not specified, a full sync of data up to now would be performed on the first sync. All syncs thereafter will be incremental. |  [optional] |
|**baseUrl** | **String** | The base URL of your Workato instance. This varies by region (e.g., https://www.workato.com for US, https://app.eu.workato.com for EU, https://app.sg.workato.com for Singapore). |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



