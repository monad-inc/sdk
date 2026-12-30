

# UpwindSecurityConfigurationFindingsSettingsConfig

Upwind Security Configuration Findings settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | The date to start fetching configuration findings from (RFC3339). If not specified, no past records will be fetched. |  [optional] |
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**organizationId** | **String** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. |  |
|**region** | **UpwindRegion** |  |  |
|**severityFilter** | **List&lt;String&gt;** | Optional filter: restrict returned findings to the specified severity levels. |  [optional] |
|**statusFilter** | **List&lt;String&gt;** | Optional filter: restrict returned findings to the specified statuses (pass/fail). |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



