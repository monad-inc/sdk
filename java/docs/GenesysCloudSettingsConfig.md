

# GenesysCloudSettingsConfig

Genesys Cloud settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, we will fetch from the current time on the first sync and use that as the initial cursor position.  Must be in RFC3339 format (e.g., \&quot;2006-01-02T15:04:05Z07:00\&quot;). |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**region** | [**RegionEnum**](#RegionEnum) | The Genesys Cloud region where your organization is hosted (e.g., us-east-1, eu-west-1). The oneof list MUST mirror the keys of RegionBaseURLs. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: RegionEnum

| Name | Value |
|---- | -----|
| US_EAST_1 | &quot;us-east-1&quot; |
| US_WEST_2 | &quot;us-west-2&quot; |
| CA_CENTRAL_1 | &quot;ca-central-1&quot; |
| EU_WEST_1 | &quot;eu-west-1&quot; |
| EU_WEST_2 | &quot;eu-west-2&quot; |
| EU_CENTRAL_1 | &quot;eu-central-1&quot; |
| AP_SOUTHEAST_2 | &quot;ap-southeast-2&quot; |
| AP_NORTHEAST_1 | &quot;ap-northeast-1&quot; |
| AP_SOUTH_1 | &quot;ap-south-1&quot; |
| AP_NORTHEAST_2 | &quot;ap-northeast-2&quot; |
| SA_EAST_1 | &quot;sa-east-1&quot; |
| ME_CENTRAL_1 | &quot;me-central-1&quot; |



