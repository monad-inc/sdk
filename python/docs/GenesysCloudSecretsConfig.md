# GenesysCloudSecretsConfig

Genesys Cloud secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.genesys_cloud_secrets_config import GenesysCloudSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GenesysCloudSecretsConfig from a JSON string
genesys_cloud_secrets_config_instance = GenesysCloudSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(GenesysCloudSecretsConfig.to_json())

# convert the object into a dict
genesys_cloud_secrets_config_dict = genesys_cloud_secrets_config_instance.to_dict()
# create an instance of GenesysCloudSecretsConfig from a dict
genesys_cloud_secrets_config_from_dict = GenesysCloudSecretsConfig.from_dict(genesys_cloud_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


