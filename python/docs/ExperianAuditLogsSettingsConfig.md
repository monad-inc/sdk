# ExperianAuditLogsSettingsConfig

Experian Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** |  | [optional] 
**base_url** | **str** | The Experian API base URL for your region. Defaults to the US production host; override for UK / EU / other regions (see Experian&#39;s OAuth 2.0 tutorial for the regional hostname pattern). | 
**client_id** | **str** | Experian application client ID used to obtain an OAuth2 access token. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**use_synthetic_data** | **bool** |  | [optional] 
**username** | **str** | Experian portal / service-account email address used in the password grant. | 

## Example

```python
from monad.models.experian_audit_logs_settings_config import ExperianAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ExperianAuditLogsSettingsConfig from a JSON string
experian_audit_logs_settings_config_instance = ExperianAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ExperianAuditLogsSettingsConfig.to_json())

# convert the object into a dict
experian_audit_logs_settings_config_dict = experian_audit_logs_settings_config_instance.to_dict()
# create an instance of ExperianAuditLogsSettingsConfig from a dict
experian_audit_logs_settings_config_from_dict = ExperianAuditLogsSettingsConfig.from_dict(experian_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


