# ConfluentAuditLogsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**ConfluentAuditLogsAuthConfig**](ConfluentAuditLogsAuthConfig.md) |  | [optional] 
**bootstrap_servers** | **List[str]** |  | 
**consumer_group** | **str** |  | 
**format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**start_offset** | [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.confluent_audit_logs_settings_config import ConfluentAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ConfluentAuditLogsSettingsConfig from a JSON string
confluent_audit_logs_settings_config_instance = ConfluentAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ConfluentAuditLogsSettingsConfig.to_json())

# convert the object into a dict
confluent_audit_logs_settings_config_dict = confluent_audit_logs_settings_config_instance.to_dict()
# create an instance of ConfluentAuditLogsSettingsConfig from a dict
confluent_audit_logs_settings_config_from_dict = ConfluentAuditLogsSettingsConfig.from_dict(confluent_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


