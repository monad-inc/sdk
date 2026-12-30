# KafkabaseSASLPlaintextVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**sasl_mechanism** | [**KafkabaseSASLMechanism**](KafkabaseSASLMechanism.md) |  | 
**username** | **str** |  | 

## Example

```python
from monad.models.kafkabase_sasl_plaintext_variant import KafkabaseSASLPlaintextVariant

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSASLPlaintextVariant from a JSON string
kafkabase_sasl_plaintext_variant_instance = KafkabaseSASLPlaintextVariant.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSASLPlaintextVariant.to_json())

# convert the object into a dict
kafkabase_sasl_plaintext_variant_dict = kafkabase_sasl_plaintext_variant_instance.to_dict()
# create an instance of KafkabaseSASLPlaintextVariant from a dict
kafkabase_sasl_plaintext_variant_from_dict = KafkabaseSASLPlaintextVariant.from_dict(kafkabase_sasl_plaintext_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


