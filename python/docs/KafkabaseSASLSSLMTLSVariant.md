# KafkabaseSASLSSLMTLSVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ca_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**sasl_mechanism** | [**KafkabaseSASLMechanism**](KafkabaseSASLMechanism.md) |  | 
**username** | **str** |  | 

## Example

```python
from monad.models.kafkabase_saslsslmtls_variant import KafkabaseSASLSSLMTLSVariant

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSASLSSLMTLSVariant from a JSON string
kafkabase_saslsslmtls_variant_instance = KafkabaseSASLSSLMTLSVariant.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSASLSSLMTLSVariant.to_json())

# convert the object into a dict
kafkabase_saslsslmtls_variant_dict = kafkabase_saslsslmtls_variant_instance.to_dict()
# create an instance of KafkabaseSASLSSLMTLSVariant from a dict
kafkabase_saslsslmtls_variant_from_dict = KafkabaseSASLSSLMTLSVariant.from_dict(kafkabase_saslsslmtls_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


