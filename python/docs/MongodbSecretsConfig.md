# MongodbSecretsConfig

MongoDB Organization Events secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**public_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.mongodb_secrets_config import MongodbSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MongodbSecretsConfig from a JSON string
mongodb_secrets_config_instance = MongodbSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(MongodbSecretsConfig.to_json())

# convert the object into a dict
mongodb_secrets_config_dict = mongodb_secrets_config_instance.to_dict()
# create an instance of MongodbSecretsConfig from a dict
mongodb_secrets_config_from_dict = MongodbSecretsConfig.from_dict(mongodb_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


