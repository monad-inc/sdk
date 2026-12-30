

# AlienvaultOtxIndicatorsSettingsConfig

AlienVault OTX Indicators settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | BackfillStartTime optionally bounds the initial full-fetch to a past RFC 3339 timestamp. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**types** | **List&lt;String&gt;** | Types restricts which indicator types are emitted; empty emits all types. |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData generates demo data instead of hitting the real OTX API. |  [optional] |



