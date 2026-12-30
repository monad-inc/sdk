

# ExperianAuditLogsSettingsConfig

Experian Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** |  |  [optional] |
|**baseUrl** | **String** | The Experian API base URL for your region. Defaults to the US production host; override for UK / EU / other regions (see Experian&#39;s OAuth 2.0 tutorial for the regional hostname pattern). |  |
|**clientId** | **String** | Experian application client ID used to obtain an OAuth2 access token. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**password** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**useSyntheticData** | **Boolean** |  |  [optional] |
|**username** | **String** | Experian portal / service-account email address used in the password grant. |  |



