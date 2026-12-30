

# FloqastAuditLogsSettingsConfig

FloQast Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from (RFC3339). If not specified, will start from the current time. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**region** | [**RegionEnum**](#RegionEnum) | FloQast data residency region. Must match the region where your FloQast organization is hosted. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: RegionEnum

| Name | Value |
|---- | -----|
| US | &quot;us&quot; |
| EU | &quot;eu&quot; |
| AU | &quot;au&quot; |



