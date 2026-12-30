# KafkabaseSecurityConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sasl_plaintext** | [**KafkabaseSASLPlaintextVariant**](KafkabaseSASLPlaintextVariant.md) |  | [optional] 
**sasl_ssl** | [**KafkabaseSASLSSLVariant**](KafkabaseSASLSSLVariant.md) |  | [optional] 
**sasl_ssl_mtls** | [**KafkabaseSASLSSLMTLSVariant**](KafkabaseSASLSSLMTLSVariant.md) |  | [optional] 
**ssl** | [**KafkabaseSSLVariant**](KafkabaseSSLVariant.md) |  | [optional] 
**ssl_mtls** | [**KafkabaseSSLMTLSVariant**](KafkabaseSSLMTLSVariant.md) |  | [optional] 
**type** | [**KafkabaseSecurityProtocol**](KafkabaseSecurityProtocol.md) |  | 

## Example

```python
from monad.models.kafkabase_security_config import KafkabaseSecurityConfig

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSecurityConfig from a JSON string
kafkabase_security_config_instance = KafkabaseSecurityConfig.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSecurityConfig.to_json())

# convert the object into a dict
kafkabase_security_config_dict = kafkabase_security_config_instance.to_dict()
# create an instance of KafkabaseSecurityConfig from a dict
kafkabase_security_config_from_dict = KafkabaseSecurityConfig.from_dict(kafkabase_security_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


