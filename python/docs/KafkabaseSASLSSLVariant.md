# KafkabaseSASLSSLVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ca_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**sasl_mechanism** | [**KafkabaseSASLMechanism**](KafkabaseSASLMechanism.md) |  | 
**username** | **str** |  | 

## Example

```python
from monad.models.kafkabase_saslssl_variant import KafkabaseSASLSSLVariant

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSASLSSLVariant from a JSON string
kafkabase_saslssl_variant_instance = KafkabaseSASLSSLVariant.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSASLSSLVariant.to_json())

# convert the object into a dict
kafkabase_saslssl_variant_dict = kafkabase_saslssl_variant_instance.to_dict()
# create an instance of KafkabaseSASLSSLVariant from a dict
kafkabase_saslssl_variant_from_dict = KafkabaseSASLSSLVariant.from_dict(kafkabase_saslssl_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


