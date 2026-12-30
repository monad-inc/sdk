

# SplunkEnterpriseSearchResultsSettingsConfig

Splunk Enterprise Search Results settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cron** | **String** | Cron expression for scheduling the ingest |  [optional] |
|**host** | **String** | Splunk Cloud hostname (e.g., myinstance.splunkcloud.com). Do not include the scheme or port. |  [optional] |
|**port** | **Integer** | REST API port (default 8089) |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**savedSearchNames** | **List&lt;String&gt;** | Names of saved searches to ingest results for. |  [optional] |



