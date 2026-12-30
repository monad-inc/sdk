# KafkaMessagesSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bootstrap_servers** | **List[str]** |  | 
**consumer_group** | **str** |  | 
**format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**security_config** | [**KafkabaseSecurityConfig**](KafkabaseSecurityConfig.md) |  | [optional] 
**start_offset** | [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**topic** | **str** |  | 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.kafka_messages_settings_config import KafkaMessagesSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of KafkaMessagesSettingsConfig from a JSON string
kafka_messages_settings_config_instance = KafkaMessagesSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(KafkaMessagesSettingsConfig.to_json())

# convert the object into a dict
kafka_messages_settings_config_dict = kafka_messages_settings_config_instance.to_dict()
# create an instance of KafkaMessagesSettingsConfig from a dict
kafka_messages_settings_config_from_dict = KafkaMessagesSettingsConfig.from_dict(kafka_messages_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


