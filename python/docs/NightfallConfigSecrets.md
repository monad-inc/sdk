# NightfallConfigSecrets

Secrets for Nightfall Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.nightfall_config_secrets import NightfallConfigSecrets

# TODO update the JSON string below
json = "{}"
# create an instance of NightfallConfigSecrets from a JSON string
nightfall_config_secrets_instance = NightfallConfigSecrets.from_json(json)
# print the JSON string representation of the object
print(NightfallConfigSecrets.to_json())

# convert the object into a dict
nightfall_config_secrets_dict = nightfall_config_secrets_instance.to_dict()
# create an instance of NightfallConfigSecrets from a dict
nightfall_config_secrets_from_dict = NightfallConfigSecrets.from_dict(nightfall_config_secrets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


