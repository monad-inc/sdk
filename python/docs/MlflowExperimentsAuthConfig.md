# MlflowExperimentsAuthConfig

Authentication mode and credentials for the MLflow server.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_type** | **str** |  | 
**basic** | [**MlflowExperimentsAuthBasicVariant**](MlflowExperimentsAuthBasicVariant.md) |  | [optional] 
**bearer** | [**MlflowExperimentsAuthBearerVariant**](MlflowExperimentsAuthBearerVariant.md) |  | [optional] 
**var_none** | **object** |  | [optional] 

## Example

```python
from monad.models.mlflow_experiments_auth_config import MlflowExperimentsAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MlflowExperimentsAuthConfig from a JSON string
mlflow_experiments_auth_config_instance = MlflowExperimentsAuthConfig.from_json(json)
# print the JSON string representation of the object
print(MlflowExperimentsAuthConfig.to_json())

# convert the object into a dict
mlflow_experiments_auth_config_dict = mlflow_experiments_auth_config_instance.to_dict()
# create an instance of MlflowExperimentsAuthConfig from a dict
mlflow_experiments_auth_config_from_dict = MlflowExperimentsAuthConfig.from_dict(mlflow_experiments_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


