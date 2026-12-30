# IslandSiemEventSettingsConfig

Island Enterprise Browser SIEM event settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audit_id** | **str** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. | 
**siem_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.island_siem_event_settings_config import IslandSiemEventSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of IslandSiemEventSettingsConfig from a JSON string
island_siem_event_settings_config_instance = IslandSiemEventSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(IslandSiemEventSettingsConfig.to_json())

# convert the object into a dict
island_siem_event_settings_config_dict = island_siem_event_settings_config_instance.to_dict()
# create an instance of IslandSiemEventSettingsConfig from a dict
island_siem_event_settings_config_from_dict = IslandSiemEventSettingsConfig.from_dict(island_siem_event_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


