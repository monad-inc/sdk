# BraintrustAuditLogsSettingsConfig

Braintrust Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601 / RFC 3339). If not specified, syncing begins from the first poll going forward. | [optional] 
**base_url** | **str** | Base URL of the Braintrust API. Defaults to the US region if left blank. | [optional] 
**organization_id** | **str** | Braintrust organization ID (UUID). | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.braintrust_audit_logs_settings_config import BraintrustAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of BraintrustAuditLogsSettingsConfig from a JSON string
braintrust_audit_logs_settings_config_instance = BraintrustAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(BraintrustAuditLogsSettingsConfig.to_json())

# convert the object into a dict
braintrust_audit_logs_settings_config_dict = braintrust_audit_logs_settings_config_instance.to_dict()
# create an instance of BraintrustAuditLogsSettingsConfig from a dict
braintrust_audit_logs_settings_config_from_dict = BraintrustAuditLogsSettingsConfig.from_dict(braintrust_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


