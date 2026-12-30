# OpenctiIndicatorsSettingsConfig

OpenCTI indicators settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Backfill start time in RFC3339 format. | [optional] 
**confidence** | **int** | Minimum confidence score for indicators (0-100). Defaults to 50. | [optional] 
**endpoint_url** | **str** | OpenCTI instance base URL (e.g. https://opencti.example.com). | [optional] 
**filter_mode** | **str** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. | [optional] 
**pattern_type** | **str** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.opencti_indicators_settings_config import OpenctiIndicatorsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenctiIndicatorsSettingsConfig from a JSON string
opencti_indicators_settings_config_instance = OpenctiIndicatorsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OpenctiIndicatorsSettingsConfig.to_json())

# convert the object into a dict
opencti_indicators_settings_config_dict = opencti_indicators_settings_config_instance.to_dict()
# create an instance of OpenctiIndicatorsSettingsConfig from a dict
opencti_indicators_settings_config_from_dict = OpenctiIndicatorsSettingsConfig.from_dict(opencti_indicators_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


