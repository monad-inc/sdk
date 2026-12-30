# LogEventsStreamConfigSecrets

Secrets for Auth0 Log Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**monad_api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.log_events_stream_config_secrets import LogEventsStreamConfigSecrets

# TODO update the JSON string below
json = "{}"
# create an instance of LogEventsStreamConfigSecrets from a JSON string
log_events_stream_config_secrets_instance = LogEventsStreamConfigSecrets.from_json(json)
# print the JSON string representation of the object
print(LogEventsStreamConfigSecrets.to_json())

# convert the object into a dict
log_events_stream_config_secrets_dict = log_events_stream_config_secrets_instance.to_dict()
# create an instance of LogEventsStreamConfigSecrets from a dict
log_events_stream_config_secrets_from_dict = LogEventsStreamConfigSecrets.from_dict(log_events_stream_config_secrets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


