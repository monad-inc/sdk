# CrowdstrikeEdrActorsInfoSettingsConfig

CrowdStrike EDR actors info settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor_type** | **str** | Type of actor. Ex: &#39;APT&#39;, &#39;eCrime&#39;, &#39;Hacktivist&#39;, &#39;Insider Threat&#39;, &#39;Nation-State&#39;, &#39;Unknown&#39;, &#39;Other&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**cloud_type** | **str** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**cron** | **str** | Cron string for scheduling the ingest of your input | [optional] 
**sort** | **str** | Order fields in ascending or descending order. Ex: &#39;created_date|asc&#39;, &#39;created_date|desc&#39;. | [optional] 
**target_industries** | **str** | Industries targeted by the actor. Ex: &#39;Financial&#39;, &#39;Healthcare&#39;, &#39;Energy&#39;, &#39;Government&#39;, &#39;Manufacturing&#39;, &#39;Technology&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.crowdstrike_edr_actors_info_settings_config import CrowdstrikeEdrActorsInfoSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CrowdstrikeEdrActorsInfoSettingsConfig from a JSON string
crowdstrike_edr_actors_info_settings_config_instance = CrowdstrikeEdrActorsInfoSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CrowdstrikeEdrActorsInfoSettingsConfig.to_json())

# convert the object into a dict
crowdstrike_edr_actors_info_settings_config_dict = crowdstrike_edr_actors_info_settings_config_instance.to_dict()
# create an instance of CrowdstrikeEdrActorsInfoSettingsConfig from a dict
crowdstrike_edr_actors_info_settings_config_from_dict = CrowdstrikeEdrActorsInfoSettingsConfig.from_dict(crowdstrike_edr_actors_info_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


