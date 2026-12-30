# MulesoftAuditLogsSettingsConfig

MuleSoft Anypoint Platform audit logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**organization_id** | **str** | Anypoint organization (business group) ID whose audit logs are queried. Used in the audit query path /audit/v2/organizations/{organization_id}/query. | 
**region** | **str** | Anypoint Platform control plane. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.mulesoft_audit_logs_settings_config import MulesoftAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MulesoftAuditLogsSettingsConfig from a JSON string
mulesoft_audit_logs_settings_config_instance = MulesoftAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MulesoftAuditLogsSettingsConfig.to_json())

# convert the object into a dict
mulesoft_audit_logs_settings_config_dict = mulesoft_audit_logs_settings_config_instance.to_dict()
# create an instance of MulesoftAuditLogsSettingsConfig from a dict
mulesoft_audit_logs_settings_config_from_dict = MulesoftAuditLogsSettingsConfig.from_dict(mulesoft_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


