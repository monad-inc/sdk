# CloudflareAccessLoginEventsSettingsConfig

Cloudflare Access Login Events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** | Cloudflare Account ID | [optional] 
**backfill_start_time** | **str** | Date to start fetching data from (RFC3339 format) | [optional] 
**identity_providers** | **List[str]** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source | [optional] 

## Example

```python
from monad.models.cloudflare_access_login_events_settings_config import CloudflareAccessLoginEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CloudflareAccessLoginEventsSettingsConfig from a JSON string
cloudflare_access_login_events_settings_config_instance = CloudflareAccessLoginEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CloudflareAccessLoginEventsSettingsConfig.to_json())

# convert the object into a dict
cloudflare_access_login_events_settings_config_dict = cloudflare_access_login_events_settings_config_instance.to_dict()
# create an instance of CloudflareAccessLoginEventsSettingsConfig from a dict
cloudflare_access_login_events_settings_config_from_dict = CloudflareAccessLoginEventsSettingsConfig.from_dict(cloudflare_access_login_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


