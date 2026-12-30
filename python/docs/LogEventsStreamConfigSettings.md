# LogEventsStreamConfigSettings

Settings for Auth0 Log Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audience** | **str** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ | [optional] 
**auth_type** | [**Auth0AuthType**](Auth0AuthType.md) |  | [optional] 
**base_url** | **str** | Base URL for the Auth0 management console | [optional] 
**input_mode** | [**LogEventsStreamInputMode**](LogEventsStreamInputMode.md) |  | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.log_events_stream_config_settings import LogEventsStreamConfigSettings

# TODO update the JSON string below
json = "{}"
# create an instance of LogEventsStreamConfigSettings from a JSON string
log_events_stream_config_settings_instance = LogEventsStreamConfigSettings.from_json(json)
# print the JSON string representation of the object
print(LogEventsStreamConfigSettings.to_json())

# convert the object into a dict
log_events_stream_config_settings_dict = log_events_stream_config_settings_instance.to_dict()
# create an instance of LogEventsStreamConfigSettings from a dict
log_events_stream_config_settings_from_dict = LogEventsStreamConfigSettings.from_dict(log_events_stream_config_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


