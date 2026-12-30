# KeyFilterKeyFilter

Optional filter applied to the object name from each notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | [**KeyFilterFilterVariant**](KeyFilterFilterVariant.md) |  | [optional] 
**type** | [**KeyFilterKeyFilterType**](KeyFilterKeyFilterType.md) |  | 

## Example

```python
from monad.models.key_filter_key_filter import KeyFilterKeyFilter

# TODO update the JSON string below
json = "{}"
# create an instance of KeyFilterKeyFilter from a JSON string
key_filter_key_filter_instance = KeyFilterKeyFilter.from_json(json)
# print the JSON string representation of the object
print(KeyFilterKeyFilter.to_json())

# convert the object into a dict
key_filter_key_filter_dict = key_filter_key_filter_instance.to_dict()
# create an instance of KeyFilterKeyFilter from a dict
key_filter_key_filter_from_dict = KeyFilterKeyFilter.from_dict(key_filter_key_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


