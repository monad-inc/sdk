# SnowflakeAuthenticationLogsSettingsConfig

Snowflake Authentication Logs Input Settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account** | **str** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. | 
**auth_type** | **str** | Authentication type: \&quot;password\&quot; or \&quot;private key\&quot; | 
**cron** | **str** | Cron string for scheduling the ingest of your input | 
**role** | **str** | The name of the Role your service account was granted which can access the target data. | 
**source** | [**SnowflakeAuthenticationLogsSource**](SnowflakeAuthenticationLogsSource.md) |  | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user** | **str** | The username of the Snowflake account used to establish the connection. | 
**warehouse** | **str** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. | 

## Example

```python
from monad.models.snowflake_authentication_logs_settings_config import SnowflakeAuthenticationLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SnowflakeAuthenticationLogsSettingsConfig from a JSON string
snowflake_authentication_logs_settings_config_instance = SnowflakeAuthenticationLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SnowflakeAuthenticationLogsSettingsConfig.to_json())

# convert the object into a dict
snowflake_authentication_logs_settings_config_dict = snowflake_authentication_logs_settings_config_instance.to_dict()
# create an instance of SnowflakeAuthenticationLogsSettingsConfig from a dict
snowflake_authentication_logs_settings_config_from_dict = SnowflakeAuthenticationLogsSettingsConfig.from_dict(snowflake_authentication_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


