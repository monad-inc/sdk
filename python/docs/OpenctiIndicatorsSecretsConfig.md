# OpenctiIndicatorsSecretsConfig

OpenCTI indicators secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.opencti_indicators_secrets_config import OpenctiIndicatorsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenctiIndicatorsSecretsConfig from a JSON string
opencti_indicators_secrets_config_instance = OpenctiIndicatorsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(OpenctiIndicatorsSecretsConfig.to_json())

# convert the object into a dict
opencti_indicators_secrets_config_dict = opencti_indicators_secrets_config_instance.to_dict()
# create an instance of OpenctiIndicatorsSecretsConfig from a dict
opencti_indicators_secrets_config_from_dict = OpenctiIndicatorsSecretsConfig.from_dict(opencti_indicators_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


