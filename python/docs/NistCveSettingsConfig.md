# NistCveSettingsConfig

NIST NVD CVE settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**backfill_start_time** | **str** | The date to start fetching modified CVEs from (RFC 3339). If unset, the input starts from the time of its first run and only pulls CVEs modified going forward. | [optional] 
**cvss_v3_severity** | [**NistCVSSV3Severity**](NistCVSSV3Severity.md) |  | [optional] 
**no_rejected** | **bool** | When true, exclude CVEs that are in the Rejected state. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.nist_cve_settings_config import NistCveSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of NistCveSettingsConfig from a JSON string
nist_cve_settings_config_instance = NistCveSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(NistCveSettingsConfig.to_json())

# convert the object into a dict
nist_cve_settings_config_dict = nist_cve_settings_config_instance.to_dict()
# create an instance of NistCveSettingsConfig from a dict
nist_cve_settings_config_from_dict = NistCveSettingsConfig.from_dict(nist_cve_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


