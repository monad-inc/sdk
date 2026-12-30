# OracleLoginEventsSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**domain** | **str** | Domain name for the Oracle Cloud service | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**username** | **str** | Username of Oracle Cloud service user with permissions to access the resource | 

## Example

```python
from monad.models.oracle_login_events_settings_config import OracleLoginEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OracleLoginEventsSettingsConfig from a JSON string
oracle_login_events_settings_config_instance = OracleLoginEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OracleLoginEventsSettingsConfig.to_json())

# convert the object into a dict
oracle_login_events_settings_config_dict = oracle_login_events_settings_config_instance.to_dict()
# create an instance of OracleLoginEventsSettingsConfig from a dict
oracle_login_events_settings_config_from_dict = OracleLoginEventsSettingsConfig.from_dict(oracle_login_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


