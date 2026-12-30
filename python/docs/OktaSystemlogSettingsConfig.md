# OktaSystemlogSettingsConfig

Okta system log settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync (90 days) of data is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**org_url** | **str** | The URL of the Okta organization | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.okta_systemlog_settings_config import OktaSystemlogSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OktaSystemlogSettingsConfig from a JSON string
okta_systemlog_settings_config_instance = OktaSystemlogSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OktaSystemlogSettingsConfig.to_json())

# convert the object into a dict
okta_systemlog_settings_config_dict = okta_systemlog_settings_config_instance.to_dict()
# create an instance of OktaSystemlogSettingsConfig from a dict
okta_systemlog_settings_config_from_dict = OktaSystemlogSettingsConfig.from_dict(okta_systemlog_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


