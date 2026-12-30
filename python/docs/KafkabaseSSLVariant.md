# KafkabaseSSLVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ca_certificate** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.kafkabase_ssl_variant import KafkabaseSSLVariant

# TODO update the JSON string below
json = "{}"
# create an instance of KafkabaseSSLVariant from a JSON string
kafkabase_ssl_variant_instance = KafkabaseSSLVariant.from_json(json)
# print the JSON string representation of the object
print(KafkabaseSSLVariant.to_json())

# convert the object into a dict
kafkabase_ssl_variant_dict = kafkabase_ssl_variant_instance.to_dict()
# create an instance of KafkabaseSSLVariant from a dict
kafkabase_ssl_variant_from_dict = KafkabaseSSLVariant.from_dict(kafkabase_ssl_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


