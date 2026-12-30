# SalesforceSearchEventsSettingsConfig

Salesforce Search Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. Salesforce retains EventLogFile data for up to 30 days. | [optional] 
**client_id** | **str** | Client ID for the input | [optional] 
**domain_url** | **str** | Domain URL for the Salesforce instance | [optional] 
**organization_id** | **str** | Organization ID for the Salesforce instance | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.salesforce_search_events_settings_config import SalesforceSearchEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SalesforceSearchEventsSettingsConfig from a JSON string
salesforce_search_events_settings_config_instance = SalesforceSearchEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(SalesforceSearchEventsSettingsConfig.to_json())

# convert the object into a dict
salesforce_search_events_settings_config_dict = salesforce_search_events_settings_config_instance.to_dict()
# create an instance of SalesforceSearchEventsSettingsConfig from a dict
salesforce_search_events_settings_config_from_dict = SalesforceSearchEventsSettingsConfig.from_dict(salesforce_search_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


