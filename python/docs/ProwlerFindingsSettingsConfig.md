# ProwlerFindingsSettingsConfig

Prowler Findings settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **List[str]** | Filter findings by cloud provider type. Valid values: alibabacloud, aws, azure, cloudflare, gcp, github, googleworkspace, iac, image, kubernetes, m365, mongodbatlas, openstack, oraclecloud. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**severity** | **List[str]** | Filter findings by severity. Valid values: critical, high, medium, low, informational. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.prowler_findings_settings_config import ProwlerFindingsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ProwlerFindingsSettingsConfig from a JSON string
prowler_findings_settings_config_instance = ProwlerFindingsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ProwlerFindingsSettingsConfig.to_json())

# convert the object into a dict
prowler_findings_settings_config_dict = prowler_findings_settings_config_instance.to_dict()
# create an instance of ProwlerFindingsSettingsConfig from a dict
prowler_findings_settings_config_from_dict = ProwlerFindingsSettingsConfig.from_dict(prowler_findings_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


