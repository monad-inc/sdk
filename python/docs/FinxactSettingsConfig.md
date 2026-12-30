# FinxactSettingsConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**pool** | **str** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**tenant** | **str** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_roles** | **List[str]** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 

## Example

```python
from monad.models.finxact_settings_config import FinxactSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of FinxactSettingsConfig from a JSON string
finxact_settings_config_instance = FinxactSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(FinxactSettingsConfig.to_json())

# convert the object into a dict
finxact_settings_config_dict = finxact_settings_config_instance.to_dict()
# create an instance of FinxactSettingsConfig from a dict
finxact_settings_config_from_dict = FinxactSettingsConfig.from_dict(finxact_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


