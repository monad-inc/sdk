# PaloAltoCloudsecuritySettingsConfig

Palo Alto Cloud Security Alerts settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, collection starts from now and does not look back. All syncs thereafter are incremental. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**url** | **str** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.palo_alto_cloudsecurity_settings_config import PaloAltoCloudsecuritySettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PaloAltoCloudsecuritySettingsConfig from a JSON string
palo_alto_cloudsecurity_settings_config_instance = PaloAltoCloudsecuritySettingsConfig.from_json(json)
# print the JSON string representation of the object
print(PaloAltoCloudsecuritySettingsConfig.to_json())

# convert the object into a dict
palo_alto_cloudsecurity_settings_config_dict = palo_alto_cloudsecurity_settings_config_instance.to_dict()
# create an instance of PaloAltoCloudsecuritySettingsConfig from a dict
palo_alto_cloudsecurity_settings_config_from_dict = PaloAltoCloudsecuritySettingsConfig.from_dict(palo_alto_cloudsecurity_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


