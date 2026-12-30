

# PaloAltoCloudsecuritySettingsConfig

Palo Alto Cloud Security Alerts settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, collection starts from now and does not look back. All syncs thereafter are incremental. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**url** | **String** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



