# CloudwatchSecretsConfig

Aws Cloudwatch secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.cloudwatch_secrets_config import CloudwatchSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CloudwatchSecretsConfig from a JSON string
cloudwatch_secrets_config_instance = CloudwatchSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CloudwatchSecretsConfig.to_json())

# convert the object into a dict
cloudwatch_secrets_config_dict = cloudwatch_secrets_config_instance.to_dict()
# create an instance of CloudwatchSecretsConfig from a dict
cloudwatch_secrets_config_from_dict = CloudwatchSecretsConfig.from_dict(cloudwatch_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


