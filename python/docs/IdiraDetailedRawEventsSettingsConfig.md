# IdiraDetailedRawEventsSettingsConfig

Idira (formerly CyberArk EPM) Detailed Raw Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | The date to start fetching events from (RFC3339). If not specified, defaults to the last 24 hours on first run. | [optional] 
**client_id** | **str** | OAuth2 client ID — the service user&#39;s username sent as HTTP Basic auth to the token endpoint. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**epm_host** | **str** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. | 
**event_types** | [**List[IdiraDetailedRawEventsEventType]**](IdiraDetailedRawEventsEventType.md) | Optional list of event types to fetch. When empty, events of every type are returned, including events not tied to a policy. | [optional] 
**identity_host** | **str** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. | 
**oauth_app_id** | **str** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**set_ids** | **List[str]** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.idira_detailed_raw_events_settings_config import IdiraDetailedRawEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of IdiraDetailedRawEventsSettingsConfig from a JSON string
idira_detailed_raw_events_settings_config_instance = IdiraDetailedRawEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(IdiraDetailedRawEventsSettingsConfig.to_json())

# convert the object into a dict
idira_detailed_raw_events_settings_config_dict = idira_detailed_raw_events_settings_config_instance.to_dict()
# create an instance of IdiraDetailedRawEventsSettingsConfig from a dict
idira_detailed_raw_events_settings_config_from_dict = IdiraDetailedRawEventsSettingsConfig.from_dict(idira_detailed_raw_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


