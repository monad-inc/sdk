# ProwlerComplianceOverviewSettingsConfig

Prowler Compliance Overview settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron string for scheduling the ingest of your input | 
**provider_alias** | **str** | Alias of the Prowler provider to trigger a scan for. This is the alias you set when adding the provider in the Prowler UI. | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.prowler_compliance_overview_settings_config import ProwlerComplianceOverviewSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ProwlerComplianceOverviewSettingsConfig from a JSON string
prowler_compliance_overview_settings_config_instance = ProwlerComplianceOverviewSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ProwlerComplianceOverviewSettingsConfig.to_json())

# convert the object into a dict
prowler_compliance_overview_settings_config_dict = prowler_compliance_overview_settings_config_instance.to_dict()
# create an instance of ProwlerComplianceOverviewSettingsConfig from a dict
prowler_compliance_overview_settings_config_from_dict = ProwlerComplianceOverviewSettingsConfig.from_dict(prowler_compliance_overview_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


