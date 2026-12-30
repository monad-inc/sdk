# IocSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. | [optional] 
**format** | **str** | Format is the output shape the API returns: json (native), stix (STIX 2.0 bundle), or stix-sentinel (Microsoft Sentinel envelope). Defaults to stix-sentinel. | [optional] 
**gti_score** | **int** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**source** | [**IocThreatListSource**](IocThreatListSource.md) |  | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData generates demo data instead of hitting the real GTI API. | [optional] 

## Example

```python
from monad.models.ioc_settings_config import IocSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of IocSettingsConfig from a JSON string
ioc_settings_config_instance = IocSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(IocSettingsConfig.to_json())

# convert the object into a dict
ioc_settings_config_dict = ioc_settings_config_instance.to_dict()
# create an instance of IocSettingsConfig from a dict
ioc_settings_config_from_dict = IocSettingsConfig.from_dict(ioc_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


