# ConfluentMessagesSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**ConfluentMessagesAuthConfig**](ConfluentMessagesAuthConfig.md) |  | [optional] 
**bootstrap_servers** | **List[str]** |  | 
**consumer_group** | **str** |  | 
**format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**start_offset** | [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**topic** | **str** |  | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.confluent_messages_settings_config import ConfluentMessagesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ConfluentMessagesSettingsConfig from a JSON string
confluent_messages_settings_config_instance = ConfluentMessagesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ConfluentMessagesSettingsConfig.to_json())

# convert the object into a dict
confluent_messages_settings_config_dict = confluent_messages_settings_config_instance.to_dict()
# create an instance of ConfluentMessagesSettingsConfig from a dict
confluent_messages_settings_config_from_dict = ConfluentMessagesSettingsConfig.from_dict(confluent_messages_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


