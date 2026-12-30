# CrowdstrikeEdrDeviceDetailsSettingsConfig

CrowdStrike EDR device details settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cloud_type** | **str** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**cron** | **str** | Cron string for scheduling the ingest of your input | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.crowdstrike_edr_device_details_settings_config import CrowdstrikeEdrDeviceDetailsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CrowdstrikeEdrDeviceDetailsSettingsConfig from a JSON string
crowdstrike_edr_device_details_settings_config_instance = CrowdstrikeEdrDeviceDetailsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CrowdstrikeEdrDeviceDetailsSettingsConfig.to_json())

# convert the object into a dict
crowdstrike_edr_device_details_settings_config_dict = crowdstrike_edr_device_details_settings_config_instance.to_dict()
# create an instance of CrowdstrikeEdrDeviceDetailsSettingsConfig from a dict
crowdstrike_edr_device_details_settings_config_from_dict = CrowdstrikeEdrDeviceDetailsSettingsConfig.from_dict(crowdstrike_edr_device_details_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


