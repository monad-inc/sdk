# MethodFinancialEventsSettingsConfig

Method Financial Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching events from on the first run; empty starts at the beginning of the current UTC day. | [optional] 
**environment** | **str** | Method environment to connect to: production, sandbox, or development. | [optional] 
**event_type** | **str** | Only collect events of this type (e.g. credit_score.increased); empty collects every type. | [optional] 
**resource_type** | **str** | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Example

```python
from monad.models.method_financial_events_settings_config import MethodFinancialEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MethodFinancialEventsSettingsConfig from a JSON string
method_financial_events_settings_config_instance = MethodFinancialEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MethodFinancialEventsSettingsConfig.to_json())

# convert the object into a dict
method_financial_events_settings_config_dict = method_financial_events_settings_config_instance.to_dict()
# create an instance of MethodFinancialEventsSettingsConfig from a dict
method_financial_events_settings_config_from_dict = MethodFinancialEventsSettingsConfig.from_dict(method_financial_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


