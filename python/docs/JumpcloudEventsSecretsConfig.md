# JumpcloudEventsSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.jumpcloud_events_secrets_config import JumpcloudEventsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of JumpcloudEventsSecretsConfig from a JSON string
jumpcloud_events_secrets_config_instance = JumpcloudEventsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(JumpcloudEventsSecretsConfig.to_json())

# convert the object into a dict
jumpcloud_events_secrets_config_dict = jumpcloud_events_secrets_config_instance.to_dict()
# create an instance of JumpcloudEventsSecretsConfig from a dict
jumpcloud_events_secrets_config_from_dict = JumpcloudEventsSecretsConfig.from_dict(jumpcloud_events_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


