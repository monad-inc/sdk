

# AnaplanAuditLogsSettingsConfig

Anaplan Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**auth** | [**AnaplanAuthConfig**](AnaplanAuthConfig.md) |  |  |
|**authUrl** | **String** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. |  [optional] |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, no past records are fetched; subsequent syncs are incremental. |  [optional] |
|**eventType** | [**EventTypeEnum**](#EventTypeEnum) | Category of audit events to collect. Defaults to all. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



## Enum: EventTypeEnum

| Name | Value |
|---- | -----|
| ALL | &quot;all&quot; |
| USER_ACTIVITY | &quot;user_activity&quot; |
| ACCESS_CONTROL | &quot;access_control&quot; |
| INT | &quot;int&quot; |
| CONN_MGMT | &quot;conn_mgmt&quot; |
| COMMENT | &quot;comment&quot; |
| BYOK | &quot;byok&quot; |
| PLAN_IQ | &quot;plan_iq&quot; |
| FORECASTER | &quot;forecaster&quot; |



