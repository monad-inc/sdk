

# IdiraDetailedRawEventsSettingsConfig

Idira (formerly CyberArk EPM) Detailed Raw Events settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | The date to start fetching events from (RFC3339). If not specified, defaults to the last 24 hours on first run. |  [optional] |
|**clientId** | **String** | OAuth2 client ID — the service user&#39;s username sent as HTTP Basic auth to the token endpoint. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**epmHost** | **String** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. |  |
|**eventTypes** | **List&lt;IdiraDetailedRawEventsEventType&gt;** | Optional list of event types to fetch. When empty, events of every type are returned, including events not tied to a policy. |  [optional] |
|**identityHost** | **String** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. |  |
|**oauthAppId** | **String** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**setIds** | **List&lt;String&gt;** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



