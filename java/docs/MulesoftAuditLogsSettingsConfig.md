

# MulesoftAuditLogsSettingsConfig

MuleSoft Anypoint Platform audit logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. |  [optional] |
|**organizationId** | **String** | Anypoint organization (business group) ID whose audit logs are queried. Used in the audit query path /audit/v2/organizations/{organization_id}/query. |  |
|**region** | [**RegionEnum**](#RegionEnum) | Anypoint Platform control plane. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: RegionEnum

| Name | Value |
|---- | -----|
| US | &quot;us&quot; |
| EU | &quot;eu&quot; |
| GOV | &quot;gov&quot; |



