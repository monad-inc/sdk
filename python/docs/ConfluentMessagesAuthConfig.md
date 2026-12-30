# ConfluentMessagesAuthConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ConfluentAPIKeyVariant**](ConfluentAPIKeyVariant.md) |  | [optional] 
**type** | **str** |  | 

## Example

```python
from monad.models.confluent_messages_auth_config import ConfluentMessagesAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ConfluentMessagesAuthConfig from a JSON string
confluent_messages_auth_config_instance = ConfluentMessagesAuthConfig.from_json(json)
# print the JSON string representation of the object
print(ConfluentMessagesAuthConfig.to_json())

# convert the object into a dict
confluent_messages_auth_config_dict = confluent_messages_auth_config_instance.to_dict()
# create an instance of ConfluentMessagesAuthConfig from a dict
confluent_messages_auth_config_from_dict = ConfluentMessagesAuthConfig.from_dict(confluent_messages_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


