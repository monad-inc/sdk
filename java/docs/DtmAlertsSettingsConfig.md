

# DtmAlertsSettingsConfig

Google Threat Intelligence DTM Alerts settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alertTypes** | **List&lt;String&gt;** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. |  [optional] |
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. |  [optional] |
|**includeDocuments** | **Boolean** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. |  [optional] |
|**mscoreGte** | **Integer** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**severities** | **List&lt;String&gt;** | Severities optionally restricts collection to specific severities. Empty collects every severity. |  [optional] |
|**statuses** | **List&lt;String&gt;** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. |  [optional] |
|**truncate** | **Integer** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData generates demo data instead of hitting the real GTI API. |  [optional] |



