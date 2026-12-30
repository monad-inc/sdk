# SplunkEnterpriseSearchResultsSettingsConfig

Splunk Enterprise Search Results settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron expression for scheduling the ingest | [optional] 
**host** | **str** | Splunk Cloud hostname (e.g., myinstance.splunkcloud.com). Do not include the scheme or port. | [optional] 
**port** | **int** | REST API port (default 8089) | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**saved_search_names** | **List[str]** | Names of saved searches to ingest results for. | [optional] 

## Example

```python
from monad.models.splunk_enterprise_search_results_settings_config import SplunkEnterpriseSearchResultsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SplunkEnterpriseSearchResultsSettingsConfig from a JSON string
splunk_enterprise_search_results_settings_config_instance = SplunkEnterpriseSearchResultsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SplunkEnterpriseSearchResultsSettingsConfig.to_json())

# convert the object into a dict
splunk_enterprise_search_results_settings_config_dict = splunk_enterprise_search_results_settings_config_instance.to_dict()
# create an instance of SplunkEnterpriseSearchResultsSettingsConfig from a dict
splunk_enterprise_search_results_settings_config_from_dict = SplunkEnterpriseSearchResultsSettingsConfig.from_dict(splunk_enterprise_search_results_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


