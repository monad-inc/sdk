# RenameKeyWhereValueEqArgumentsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The key to rename | [optional] 
**new_key** | **str** | The new key to rename to | [optional] 
**on_target_exists** | [**OperationTargetExistsMode**](OperationTargetExistsMode.md) |  | [optional] 
**value** | **object** |  | [optional] 

## Example

```python
from monad.models.rename_key_where_value_eq_arguments_config import RenameKeyWhereValueEqArgumentsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RenameKeyWhereValueEqArgumentsConfig from a JSON string
rename_key_where_value_eq_arguments_config_instance = RenameKeyWhereValueEqArgumentsConfig.from_json(json)
# print the JSON string representation of the object
print(RenameKeyWhereValueEqArgumentsConfig.to_json())

# convert the object into a dict
rename_key_where_value_eq_arguments_config_dict = rename_key_where_value_eq_arguments_config_instance.to_dict()
# create an instance of RenameKeyWhereValueEqArgumentsConfig from a dict
rename_key_where_value_eq_arguments_config_from_dict = RenameKeyWhereValueEqArgumentsConfig.from_dict(rename_key_where_value_eq_arguments_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


