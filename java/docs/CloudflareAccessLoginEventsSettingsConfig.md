

# CloudflareAccessLoginEventsSettingsConfig

Cloudflare Access Login Events settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** | Cloudflare Account ID |  [optional] |
|**backfillStartTime** | **String** | Date to start fetching data from (RFC3339 format) |  [optional] |
|**identityProviders** | **List&lt;String&gt;** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source |  [optional] |



