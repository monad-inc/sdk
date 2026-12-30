# ProwlerComplianceOverviewSecretsConfig

Prowler Compliance Overview secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.prowler_compliance_overview_secrets_config import ProwlerComplianceOverviewSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ProwlerComplianceOverviewSecretsConfig from a JSON string
prowler_compliance_overview_secrets_config_instance = ProwlerComplianceOverviewSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(ProwlerComplianceOverviewSecretsConfig.to_json())

# convert the object into a dict
prowler_compliance_overview_secrets_config_dict = prowler_compliance_overview_secrets_config_instance.to_dict()
# create an instance of ProwlerComplianceOverviewSecretsConfig from a dict
prowler_compliance_overview_secrets_config_from_dict = ProwlerComplianceOverviewSecretsConfig.from_dict(prowler_compliance_overview_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


