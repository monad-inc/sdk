# CloudflareAccessLoginEventsSecretsConfig

Cloudflare Access Login Events secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.cloudflare_access_login_events_secrets_config import CloudflareAccessLoginEventsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CloudflareAccessLoginEventsSecretsConfig from a JSON string
cloudflare_access_login_events_secrets_config_instance = CloudflareAccessLoginEventsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CloudflareAccessLoginEventsSecretsConfig.to_json())

# convert the object into a dict
cloudflare_access_login_events_secrets_config_dict = cloudflare_access_login_events_secrets_config_instance.to_dict()
# create an instance of CloudflareAccessLoginEventsSecretsConfig from a dict
cloudflare_access_login_events_secrets_config_from_dict = CloudflareAccessLoginEventsSecretsConfig.from_dict(cloudflare_access_login_events_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


