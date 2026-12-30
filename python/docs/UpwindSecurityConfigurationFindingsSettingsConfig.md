# UpwindSecurityConfigurationFindingsSettingsConfig

Upwind Security Configuration Findings settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | The date to start fetching configuration findings from (RFC3339). If not specified, no past records will be fetched. | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**organization_id** | **str** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**severity_filter** | **List[str]** | Optional filter: restrict returned findings to the specified severity levels. | [optional] 
**status_filter** | **List[str]** | Optional filter: restrict returned findings to the specified statuses (pass/fail). | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.upwind_security_configuration_findings_settings_config import UpwindSecurityConfigurationFindingsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of UpwindSecurityConfigurationFindingsSettingsConfig from a JSON string
upwind_security_configuration_findings_settings_config_instance = UpwindSecurityConfigurationFindingsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(UpwindSecurityConfigurationFindingsSettingsConfig.to_json())

# convert the object into a dict
upwind_security_configuration_findings_settings_config_dict = upwind_security_configuration_findings_settings_config_instance.to_dict()
# create an instance of UpwindSecurityConfigurationFindingsSettingsConfig from a dict
upwind_security_configuration_findings_settings_config_from_dict = UpwindSecurityConfigurationFindingsSettingsConfig.from_dict(upwind_security_configuration_findings_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


