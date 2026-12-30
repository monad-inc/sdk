# SplunkEnterpriseSearchResultsSecretsConfig

Splunk Enterprise Search Results secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.splunk_enterprise_search_results_secrets_config import SplunkEnterpriseSearchResultsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkEnterpriseSearchResultsSecretsConfig from a JSON string
splunk_enterprise_search_results_secrets_config_instance = SplunkEnterpriseSearchResultsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkEnterpriseSearchResultsSecretsConfig.to_json())

# convert the object into a dict
splunk_enterprise_search_results_secrets_config_dict = splunk_enterprise_search_results_secrets_config_instance.to_dict()
# create an instance of SplunkEnterpriseSearchResultsSecretsConfig from a dict
splunk_enterprise_search_results_secrets_config_from_dict = SplunkEnterpriseSearchResultsSecretsConfig.from_dict(splunk_enterprise_search_results_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


