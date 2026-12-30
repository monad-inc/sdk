# MlflowExperimentsSettingsConfig

MLflow Experiments settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth** | [**MlflowExperimentsAuthConfig**](MlflowExperimentsAuthConfig.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601 / RFC 3339). | [optional] 
**base_url** | **str** | Base URL of the MLflow tracking server. Must use HTTPS. Example: https://mlflow.example.com | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.mlflow_experiments_settings_config import MlflowExperimentsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MlflowExperimentsSettingsConfig from a JSON string
mlflow_experiments_settings_config_instance = MlflowExperimentsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MlflowExperimentsSettingsConfig.to_json())

# convert the object into a dict
mlflow_experiments_settings_config_dict = mlflow_experiments_settings_config_instance.to_dict()
# create an instance of MlflowExperimentsSettingsConfig from a dict
mlflow_experiments_settings_config_from_dict = MlflowExperimentsSettingsConfig.from_dict(mlflow_experiments_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


