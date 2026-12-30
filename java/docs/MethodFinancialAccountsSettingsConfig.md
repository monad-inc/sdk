

# MethodFinancialAccountsSettingsConfig

Method Financial Accounts settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountType** | [**AccountTypeEnum**](#AccountTypeEnum) | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. |  [optional] |
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**cron** | **String** | Cron expression controlling how often the snapshot runs. Drives the pipeline schedule and enables cross-run dedup for this cron input. |  |
|**environment** | [**EnvironmentEnum**](#EnvironmentEnum) | Method environment to connect to: production, sandbox, or development. |  [optional] |
|**useSyntheticData** | **Boolean** | UseSyntheticData emits generated sample records instead of calling the API. |  [optional] |



## Enum: AccountTypeEnum

| Name | Value |
|---- | -----|
| ALL | &quot;all&quot; |
| ACH | &quot;ach&quot; |
| LIABILITY | &quot;liability&quot; |



## Enum: EnvironmentEnum

| Name | Value |
|---- | -----|
| PRODUCTION | &quot;production&quot; |
| SANDBOX | &quot;sandbox&quot; |
| DEVELOPMENT | &quot;development&quot; |



