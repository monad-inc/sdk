# ProwlerFindingsSecretsConfig

Prowler Findings secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.prowler_findings_secrets_config import ProwlerFindingsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ProwlerFindingsSecretsConfig from a JSON string
prowler_findings_secrets_config_instance = ProwlerFindingsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(ProwlerFindingsSecretsConfig.to_json())

# convert the object into a dict
prowler_findings_secrets_config_dict = prowler_findings_secrets_config_instance.to_dict()
# create an instance of ProwlerFindingsSecretsConfig from a dict
prowler_findings_secrets_config_from_dict = ProwlerFindingsSecretsConfig.from_dict(prowler_findings_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


