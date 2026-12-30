# AtlassianCronSettingsConfig

Atlassian settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cloud_id** | **str** | This is your cloudID in atlassian.  To get it visit https://&lt;domain&gt;.atlassian.net/_edge/tenant_info | [optional] 
**cron** | **str** | Cron expression for scheduling the input | [optional] 
**email** | **str** | The email address associated with your Atlassian account used to access Jira | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.atlassian_cron_settings_config import AtlassianCronSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AtlassianCronSettingsConfig from a JSON string
atlassian_cron_settings_config_instance = AtlassianCronSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AtlassianCronSettingsConfig.to_json())

# convert the object into a dict
atlassian_cron_settings_config_dict = atlassian_cron_settings_config_instance.to_dict()
# create an instance of AtlassianCronSettingsConfig from a dict
atlassian_cron_settings_config_from_dict = AtlassianCronSettingsConfig.from_dict(atlassian_cron_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


