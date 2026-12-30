

# FinxactErrlogSettingsConfig

Finxact errLog settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from on the first sync. Subsequent syncs are incremental via the errDtm cursor. If empty, the cursor defaults to time.Now() and no past records are fetched. |  [optional] |
|**clientId** | **String** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**fetchResponses** | **Boolean** | When true, for each errLog record the input issues a follow-up GET /model/v1/errLog/{_Id} and attaches the individual-record payload under a \&quot;detail\&quot; field (the single-record endpoint returns fields not present on the list view). Defaults to false |  [optional] |
|**pool** | **String** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. |  [optional] |
|**tenant** | **String** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**userRoles** | **List&lt;String&gt;** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. |  |



