

# NistCveSettingsConfig

NIST NVD CVE settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**backfillStartTime** | **String** | The date to start fetching modified CVEs from (RFC 3339). If unset, the input starts from the time of its first run and only pulls CVEs modified going forward. |  [optional] |
|**cvssV3Severity** | **NistCVSSV3Severity** |  |  [optional] |
|**noRejected** | **Boolean** | When true, exclude CVEs that are in the Rejected state. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



