# GenesysCloudSettingsConfig

Genesys Cloud settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, we will fetch from the current time on the first sync and use that as the initial cursor position.  Must be in RFC3339 format (e.g., \&quot;2006-01-02T15:04:05Z07:00\&quot;). | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | The Genesys Cloud region where your organization is hosted (e.g., us-east-1, eu-west-1). The oneof list MUST mirror the keys of RegionBaseURLs. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.genesys_cloud_settings_config import GenesysCloudSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GenesysCloudSettingsConfig from a JSON string
genesys_cloud_settings_config_instance = GenesysCloudSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GenesysCloudSettingsConfig.to_json())

# convert the object into a dict
genesys_cloud_settings_config_dict = genesys_cloud_settings_config_instance.to_dict()
# create an instance of GenesysCloudSettingsConfig from a dict
genesys_cloud_settings_config_from_dict = GenesysCloudSettingsConfig.from_dict(genesys_cloud_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


