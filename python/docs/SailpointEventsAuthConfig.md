# SailpointEventsAuthConfig

OAuth2 credentials for authenticating with the SailPoint API

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | OAuth2 Client ID for authenticating with the SailPoint API | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.sailpoint_events_auth_config import SailpointEventsAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SailpointEventsAuthConfig from a JSON string
sailpoint_events_auth_config_instance = SailpointEventsAuthConfig.from_json(json)
# print the JSON string representation of the object
print(SailpointEventsAuthConfig.to_json())

# convert the object into a dict
sailpoint_events_auth_config_dict = sailpoint_events_auth_config_instance.to_dict()
# create an instance of SailpointEventsAuthConfig from a dict
sailpoint_events_auth_config_from_dict = SailpointEventsAuthConfig.from_dict(sailpoint_events_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


