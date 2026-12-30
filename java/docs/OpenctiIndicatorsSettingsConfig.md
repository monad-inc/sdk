

# OpenctiIndicatorsSettingsConfig

OpenCTI indicators settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Backfill start time in RFC3339 format. |  [optional] |
|**confidence** | **Integer** | Minimum confidence score for indicators (0-100). Defaults to 50. |  [optional] |
|**endpointUrl** | **String** | OpenCTI instance base URL (e.g. https://opencti.example.com). |  [optional] |
|**filterMode** | **String** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. |  [optional] |
|**patternType** | **String** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



