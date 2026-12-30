# TenableVulnerabilitiesSettingsConfig

Tenable vulnerabilities settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching vulnerabilities from. If not specified, only vulnerabilities found after the first sync are fetched. All syncs thereafter will have incremental data. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**states** | **List[str]** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. The state filter is applied independently of the export&#39;s indexed_at window, so without FIXED a finding that gets fixed simply stops appearing and the transition is never delivered. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.tenable_vulnerabilities_settings_config import TenableVulnerabilitiesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TenableVulnerabilitiesSettingsConfig from a JSON string
tenable_vulnerabilities_settings_config_instance = TenableVulnerabilitiesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(TenableVulnerabilitiesSettingsConfig.to_json())

# convert the object into a dict
tenable_vulnerabilities_settings_config_dict = tenable_vulnerabilities_settings_config_instance.to_dict()
# create an instance of TenableVulnerabilitiesSettingsConfig from a dict
tenable_vulnerabilities_settings_config_from_dict = TenableVulnerabilitiesSettingsConfig.from_dict(tenable_vulnerabilities_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


