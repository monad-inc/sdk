

# UpwindSecurityThreatDetectionsSettingsConfig

Upwind Security Threat Detections settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | The date to start fetching threat detections from (RFC3339). If not specified, no past records will be fetched. |  [optional] |
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**enrichDetails** | **Boolean** | Fetch each detection&#39;s detail record and add it under detail_record. |  [optional] |
|**organizationId** | **String** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. |  |
|**region** | **UpwindRegion** |  |  |
|**severity** | [**SeverityEnum**](#SeverityEnum) | Optional filter: only collect detections of this severity. The API accepts one severity per request. |  [optional] |
|**statusFilter** | **List&lt;String&gt;** | Optional filter: restrict returned detections to the specified statuses. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: SeverityEnum

| Name | Value |
|---- | -----|
| CRITICAL | &quot;CRITICAL&quot; |
| HIGH | &quot;HIGH&quot; |
| MEDIUM | &quot;MEDIUM&quot; |
| LOW | &quot;LOW&quot; |



