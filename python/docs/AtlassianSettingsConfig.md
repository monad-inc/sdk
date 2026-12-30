# AtlassianSettingsConfig

Atlassian settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of data upto now would be performed on the first sync. All syncs thereafter will be incremental. | [optional] 
**cloud_id** | **str** | This is your cloudID in atlassian.  To get it visit https://&lt;domain&gt;.atlassian.net/_edge/tenant_info | [optional] 
**email** | **str** | The email address associated with your Atlassian account used to access Jira | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.atlassian_settings_config import AtlassianSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AtlassianSettingsConfig from a JSON string
atlassian_settings_config_instance = AtlassianSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AtlassianSettingsConfig.to_json())

# convert the object into a dict
atlassian_settings_config_dict = atlassian_settings_config_instance.to_dict()
# create an instance of AtlassianSettingsConfig from a dict
atlassian_settings_config_from_dict = AtlassianSettingsConfig.from_dict(atlassian_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


