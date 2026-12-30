

# MethodFinancialWebhooksSettingsConfig

Method Financial Webhooks settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**cron** | **String** | Cron expression controlling how often the snapshot runs. |  |
|**environment** | [**EnvironmentEnum**](#EnvironmentEnum) | Method environment to connect to: production, sandbox, or development; empty means production. |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData emits generated sample records instead of calling the API. |  [optional] |



## Enum: EnvironmentEnum

| Name | Value |
|---- | -----|
| PRODUCTION | &quot;production&quot; |
| SANDBOX | &quot;sandbox&quot; |
| DEVELOPMENT | &quot;development&quot; |



