

# GithubDependabotAlertsSettingsConfig

GitHub Dependabot Alerts settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cron** | **String** | Cron expression for scheduling the input. |  [optional] |
|**personalAccessToken** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**severity** | **List&lt;String&gt;** | Filter alerts by severity. |  [optional] |
|**source** | [**GithubDependabotAlertsSourceConfig**](GithubDependabotAlertsSourceConfig.md) |  |  [optional] |
|**state** | **List&lt;String&gt;** | Filter alerts by state. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



