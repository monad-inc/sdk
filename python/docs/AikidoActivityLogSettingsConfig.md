# AikidoActivityLogSettingsConfig

Aikido Activity Log settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action_filter** | **str** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. | [optional] 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**client_id** | **str** | OAuth2 Client ID for API authentication. | [optional] 
**cloud_id** | **str** | CloudID is an optional Aikido cloud integration ID to scope results. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**repository_id** | **str** | RepositoryID is an optional Aikido repository ID to scope results. | [optional] 
**search** | **str** | Free-text search term to filter activity log entries. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_type_filter** | **str** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. | [optional] 

## Example

```python
from monad.models.aikido_activity_log_settings_config import AikidoActivityLogSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AikidoActivityLogSettingsConfig from a JSON string
aikido_activity_log_settings_config_instance = AikidoActivityLogSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AikidoActivityLogSettingsConfig.to_json())

# convert the object into a dict
aikido_activity_log_settings_config_dict = aikido_activity_log_settings_config_instance.to_dict()
# create an instance of AikidoActivityLogSettingsConfig from a dict
aikido_activity_log_settings_config_from_dict = AikidoActivityLogSettingsConfig.from_dict(aikido_activity_log_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


