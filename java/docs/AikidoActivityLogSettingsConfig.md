

# AikidoActivityLogSettingsConfig

Aikido Activity Log settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**actionFilter** | **String** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. |  [optional] |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. |  [optional] |
|**clientId** | **String** | OAuth2 Client ID for API authentication. |  [optional] |
|**cloudId** | **String** | CloudID is an optional Aikido cloud integration ID to scope results. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**repositoryId** | **String** | RepositoryID is an optional Aikido repository ID to scope results. |  [optional] |
|**search** | **String** | Free-text search term to filter activity log entries. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**userTypeFilter** | **String** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. |  [optional] |



