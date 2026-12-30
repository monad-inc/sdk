

# TenableVulnerabilitiesSettingsConfig

Tenable vulnerabilities settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching vulnerabilities from. If not specified, only vulnerabilities found after the first sync are fetched. All syncs thereafter will have incremental data. |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**states** | **Set&lt;String&gt;** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. The state filter is applied independently of the export&#39;s indexed_at window, so without FIXED a finding that gets fixed simply stops appearing and the transition is never delivered. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



