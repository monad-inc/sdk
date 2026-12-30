# AlienvaultOtxCommonSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | BackfillStartTime optionally bounds the initial full-fetch to a past RFC 3339 timestamp. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData generates demo data instead of hitting the real OTX API. | [optional] 

## Example

```python
from monad.models.alienvault_otx_common_settings import AlienvaultOtxCommonSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AlienvaultOtxCommonSettings from a JSON string
alienvault_otx_common_settings_instance = AlienvaultOtxCommonSettings.from_json(json)
# print the JSON string representation of the object
print(AlienvaultOtxCommonSettings.to_json())

# convert the object into a dict
alienvault_otx_common_settings_dict = alienvault_otx_common_settings_instance.to_dict()
# create an instance of AlienvaultOtxCommonSettings from a dict
alienvault_otx_common_settings_from_dict = AlienvaultOtxCommonSettings.from_dict(alienvault_otx_common_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


