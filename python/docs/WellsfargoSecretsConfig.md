# WellsfargoSecretsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consumer_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**consumer_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.wellsfargo_secrets_config import WellsfargoSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of WellsfargoSecretsConfig from a JSON string
wellsfargo_secrets_config_instance = WellsfargoSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(WellsfargoSecretsConfig.to_json())

# convert the object into a dict
wellsfargo_secrets_config_dict = wellsfargo_secrets_config_instance.to_dict()
# create an instance of WellsfargoSecretsConfig from a dict
wellsfargo_secrets_config_from_dict = WellsfargoSecretsConfig.from_dict(wellsfargo_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


