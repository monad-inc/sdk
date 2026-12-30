# PersonaSecretConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.persona_secret_config import PersonaSecretConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PersonaSecretConfig from a JSON string
persona_secret_config_instance = PersonaSecretConfig.from_json(json)
# print the JSON string representation of the object
print(PersonaSecretConfig.to_json())

# convert the object into a dict
persona_secret_config_dict = persona_secret_config_instance.to_dict()
# create an instance of PersonaSecretConfig from a dict
persona_secret_config_from_dict = PersonaSecretConfig.from_dict(persona_secret_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


