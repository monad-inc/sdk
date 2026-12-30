# ConfluentAPIKeyVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | **str** |  | 
**api_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.confluent_api_key_variant import ConfluentAPIKeyVariant

# TODO update the JSON string below
json = "{}"
# create an instance of ConfluentAPIKeyVariant from a JSON string
confluent_api_key_variant_instance = ConfluentAPIKeyVariant.from_json(json)
# print the JSON string representation of the object
print(ConfluentAPIKeyVariant.to_json())

# convert the object into a dict
confluent_api_key_variant_dict = confluent_api_key_variant_instance.to_dict()
# create an instance of ConfluentAPIKeyVariant from a dict
confluent_api_key_variant_from_dict = ConfluentAPIKeyVariant.from_dict(confluent_api_key_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


