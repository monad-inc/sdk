

# TenableVulnerabilitiesCronSettingsConfig

Tenable vulnerabilities settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cron** | **String** | Cron expression to schedule the data collection. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**states** | **Set&lt;String&gt;** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. Include FIXED to also receive remediation records. |  [optional] |



