

# SailpointEventsSettingsConfig

SailPoint Events settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from |  [optional] |
|**cloudType** | [**CloudTypeEnum**](#CloudTypeEnum) | Which SailPoint cloud your tenant is hosted in. Defaults to Commercial. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**searchDelayMinutes** | **Integer** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. |  [optional] |
|**tenant** | **String** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: CloudTypeEnum

| Name | Value |
|---- | -----|
| COMMERCIAL | &quot;commercial&quot; |
| FEDRAMP | &quot;fedramp&quot; |



