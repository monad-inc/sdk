# KafkabaseSSLMTLSVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ca_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.kafkabase_sslmtls_variant import KafkabaseSSLMTLSVariant

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSSLMTLSVariant from a JSON string
kafkabase_sslmtls_variant_instance = KafkabaseSSLMTLSVariant.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSSLMTLSVariant.to_json())

# convert the object into a dict
kafkabase_sslmtls_variant_dict = kafkabase_sslmtls_variant_instance.to_dict()
# create an instance of KafkabaseSSLMTLSVariant from a dict
kafkabase_sslmtls_variant_from_dict = KafkabaseSSLMTLSVariant.from_dict(kafkabase_sslmtls_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


