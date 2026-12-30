

# IocSettingsConfig


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. |  [optional] |
|**format** | [**FormatEnum**](#FormatEnum) | Format is the output shape the API returns: json (native), stix (STIX 2.0 bundle), or stix-sentinel (Microsoft Sentinel envelope). Defaults to stix-sentinel. |  [optional] |
|**gtiScore** | **Integer** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**source** | [**IocThreatListSource**](IocThreatListSource.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData generates demo data instead of hitting the real GTI API. |  [optional] |



## Enum: FormatEnum

| Name | Value |
|---- | -----|
| JSON | &quot;json&quot; |
| STIX | &quot;stix&quot; |
| STIX_SENTINEL | &quot;stix-sentinel&quot; |



