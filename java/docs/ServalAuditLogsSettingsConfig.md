

# ServalAuditLogsSettingsConfig

Serval Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** |  |  [optional] |
|**clientId** | **String** | Client ID of a Serval organization-scoped API key. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**region** | [**RegionEnum**](#RegionEnum) | Data residency region of the Serval organization; picks the API base URL. |  |
|**useSyntheticData** | **Boolean** |  |  [optional] |



## Enum: RegionEnum

| Name | Value |
|---- | -----|
| US | &quot;us&quot; |
| EU | &quot;eu&quot; |



