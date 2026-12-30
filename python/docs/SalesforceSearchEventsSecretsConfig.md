# SalesforceSearchEventsSecretsConfig

Salesforce Search Events secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.salesforce_search_events_secrets_config import SalesforceSearchEventsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of SalesforceSearchEventsSecretsConfig from a JSON string
salesforce_search_events_secrets_config_instance = SalesforceSearchEventsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(SalesforceSearchEventsSecretsConfig.to_json())

# convert the object into a dict
salesforce_search_events_secrets_config_dict = salesforce_search_events_secrets_config_instance.to_dict()
# create an instance of SalesforceSearchEventsSecretsConfig from a dict
salesforce_search_events_secrets_config_from_dict = SalesforceSearchEventsSecretsConfig.from_dict(salesforce_search_events_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


