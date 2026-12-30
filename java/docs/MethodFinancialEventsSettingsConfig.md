

# MethodFinancialEventsSettingsConfig

Method Financial Events settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching events from on the first run; empty starts at the beginning of the current UTC day. |  [optional] |
|**environment** | [**EnvironmentEnum**](#EnvironmentEnum) | Method environment to connect to: production, sandbox, or development. |  [optional] |
|**eventType** | **String** | Only collect events of this type (e.g. credit_score.increased); empty collects every type. |  [optional] |
|**resourceType** | [**ResourceTypeEnum**](#ResourceTypeEnum) | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData emits generated sample records instead of calling the API. |  [optional] |



## Enum: EnvironmentEnum

| Name | Value |
|---- | -----|
| PRODUCTION | &quot;production&quot; |
| SANDBOX | &quot;sandbox&quot; |
| DEVELOPMENT | &quot;development&quot; |



## Enum: ResourceTypeEnum

| Name | Value |
|---- | -----|
| ALL | &quot;all&quot; |
| PAYMENT | &quot;payment&quot; |
| ENTITY | &quot;entity&quot; |
| ACCOUNT | &quot;account&quot; |
| CREDIT_SCORE | &quot;credit_score&quot; |



