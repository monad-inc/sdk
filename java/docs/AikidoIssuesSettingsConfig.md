

# AikidoIssuesSettingsConfig

Aikido Issues settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clientId** | **String** | OAuth2 Client ID for API authentication. |  [optional] |
|**cron** | **String** | Cron expression for scheduling the input. |  [optional] |
|**filterCodeRepoId** | **String** | Filter issues to only those belonging to a given code repo. |  [optional] |
|**filterContainerRepoId** | **String** | Filter issues to only those belonging to a given container repo. |  [optional] |
|**filterIssueType** | **String** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. |  [optional] |
|**filterLanguage** | **String** | Filter issues by programming language, e.g. JS, GO, PY. |  [optional] |
|**filterSeverity** | **String** | Filter issues by severity. Allowed values: critical, high, medium, low. |  [optional] |
|**filterStatus** | **String** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



