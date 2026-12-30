

# OracleOciAuditEventsSettingsConfig

Oracle OCI Audit events settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. OCI Audit retains events for one year. |  [optional] |
|**compartmentOcid** | **String** | OCID of the compartment whose _Audit log group is searched. The root compartment&#39;s OCID is the tenancy OCID. |  |
|**eventTypes** | **List&lt;String&gt;** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. |  |
|**fingerprint** | **String** | Fingerprint of the uploaded API signing key. |  |
|**privateKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**privateKeyPassphrase** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**region** | **String** | OCI region identifier the Logging Search endpoint is resolved from. |  |
|**tenancyOcid** | **String** | OCID of the tenancy the API signing key belongs to. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**userOcid** | **String** | OCID of the API user the signing key is registered against. |  |



