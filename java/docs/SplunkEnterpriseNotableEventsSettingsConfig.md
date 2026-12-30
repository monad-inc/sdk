

# SplunkEnterpriseNotableEventsSettingsConfig


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cron** | **String** | Cron is the schedule for running the input. |  |
|**host** | **String** | Host is the Splunk hostname without scheme (e.g., localhost or splunk.example.com). |  |
|**port** | **Integer** | Port is the Splunk REST API port. Defaults to 8089 if not specified. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**skipSslVerification** | **Boolean** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. |  [optional] |



