# MlflowExperimentsAuthBasicVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | **str** |  | 

## Example

```python
from monad.models.mlflow_experiments_auth_basic_variant import MlflowExperimentsAuthBasicVariant

# TODO update the JSON string below
json = "{}"
# create an instance of MlflowExperimentsAuthBasicVariant from a JSON string
mlflow_experiments_auth_basic_variant_instance = MlflowExperimentsAuthBasicVariant.from_json(json)
# print the JSON string representation of the object
print(MlflowExperimentsAuthBasicVariant.to_json())

# convert the object into a dict
mlflow_experiments_auth_basic_variant_dict = mlflow_experiments_auth_basic_variant_instance.to_dict()
# create an instance of MlflowExperimentsAuthBasicVariant from a dict
mlflow_experiments_auth_basic_variant_from_dict = MlflowExperimentsAuthBasicVariant.from_dict(mlflow_experiments_auth_basic_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


