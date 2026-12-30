# ContactCenterOperationLogsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** | Zoom account ID of the Server-to-Server OAuth app. | 
**backfill_start_time** | **str** | Date to start fetching data from. Defaults to the current time. | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.contact_center_operation_logs_settings_config import ContactCenterOperationLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ContactCenterOperationLogsSettingsConfig from a JSON string
contact_center_operation_logs_settings_config_instance = ContactCenterOperationLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ContactCenterOperationLogsSettingsConfig.to_json())

# convert the object into a dict
contact_center_operation_logs_settings_config_dict = contact_center_operation_logs_settings_config_instance.to_dict()
# create an instance of ContactCenterOperationLogsSettingsConfig from a dict
contact_center_operation_logs_settings_config_from_dict = ContactCenterOperationLogsSettingsConfig.from_dict(contact_center_operation_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


