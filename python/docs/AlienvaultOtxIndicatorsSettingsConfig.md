# AlienvaultOtxIndicatorsSettingsConfig

AlienVault OTX Indicators settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | BackfillStartTime optionally bounds the initial full-fetch to a past RFC 3339 timestamp. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**types** | **List[str]** | Types restricts which indicator types are emitted; empty emits all types. | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData generates demo data instead of hitting the real OTX API. | [optional] 

## Example

```python
from monad.models.alienvault_otx_indicators_settings_config import AlienvaultOtxIndicatorsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AlienvaultOtxIndicatorsSettingsConfig from a JSON string
alienvault_otx_indicators_settings_config_instance = AlienvaultOtxIndicatorsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AlienvaultOtxIndicatorsSettingsConfig.to_json())

# convert the object into a dict
alienvault_otx_indicators_settings_config_dict = alienvault_otx_indicators_settings_config_instance.to_dict()
# create an instance of AlienvaultOtxIndicatorsSettingsConfig from a dict
alienvault_otx_indicators_settings_config_from_dict = AlienvaultOtxIndicatorsSettingsConfig.from_dict(alienvault_otx_indicators_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


