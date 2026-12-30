# AppleBusinessAuditEventsSettingsConfig

Apple Business Audit Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching audit events from (ISO 8601). If not specified, only events created after the input first runs are fetched. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.apple_business_audit_events_settings_config import AppleBusinessAuditEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AppleBusinessAuditEventsSettingsConfig from a JSON string
apple_business_audit_events_settings_config_instance = AppleBusinessAuditEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AppleBusinessAuditEventsSettingsConfig.to_json())

# convert the object into a dict
apple_business_audit_events_settings_config_dict = apple_business_audit_events_settings_config_instance.to_dict()
# create an instance of AppleBusinessAuditEventsSettingsConfig from a dict
apple_business_audit_events_settings_config_from_dict = AppleBusinessAuditEventsSettingsConfig.from_dict(apple_business_audit_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


