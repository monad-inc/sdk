# AnthropicComplianceActivitiesSettingsConfig

Anthropic compliance activities settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** |  | [optional] 
**organization_ids** | **str** |  | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.anthropic_compliance_activities_settings_config import AnthropicComplianceActivitiesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicComplianceActivitiesSettingsConfig from a JSON string
anthropic_compliance_activities_settings_config_instance = AnthropicComplianceActivitiesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicComplianceActivitiesSettingsConfig.to_json())

# convert the object into a dict
anthropic_compliance_activities_settings_config_dict = anthropic_compliance_activities_settings_config_instance.to_dict()
# create an instance of AnthropicComplianceActivitiesSettingsConfig from a dict
anthropic_compliance_activities_settings_config_from_dict = AnthropicComplianceActivitiesSettingsConfig.from_dict(anthropic_compliance_activities_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


