

# OracleOciLogsSettingsConfig

Oracle OCI Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. Unset starts from when the input is created. |  [optional] |
|**compartmentOcid** | **String** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. |  |
|**fingerprint** | **String** | Fingerprint of the uploaded API signing key. |  |
|**ingestionDelay** | **Integer** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. |  [optional] |
|**logGroupOcid** | **String** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. |  [optional] |
|**logOcid** | **String** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. |  [optional] |
|**privateKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**privateKeyPassphrase** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**queryFilter** | **String** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**region** | **String** | OCI region identifier the Logging Search endpoint is resolved from. |  |
|**tenancyOcid** | **String** | OCID of the tenancy the API signing key belongs to. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**userOcid** | **String** | OCID of the API user the signing key is registered against. |  |



