# FinxactErrlogSettingsConfig

Finxact errLog settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from on the first sync. Subsequent syncs are incremental via the errDtm cursor. If empty, the cursor defaults to time.Now() and no past records are fetched. | [optional] 
**client_id** | **str** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**fetch_responses** | **bool** | When true, for each errLog record the input issues a follow-up GET /model/v1/errLog/{_Id} and attaches the individual-record payload under a \&quot;detail\&quot; field (the single-record endpoint returns fields not present on the list view). Defaults to false | [optional] 
**pool** | **str** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**tenant** | **str** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_roles** | **List[str]** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 

## Example

```python
from monad.models.finxact_errlog_settings_config import FinxactErrlogSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of FinxactErrlogSettingsConfig from a JSON string
finxact_errlog_settings_config_instance = FinxactErrlogSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(FinxactErrlogSettingsConfig.to_json())

# convert the object into a dict
finxact_errlog_settings_config_dict = finxact_errlog_settings_config_instance.to_dict()
# create an instance of FinxactErrlogSettingsConfig from a dict
finxact_errlog_settings_config_from_dict = FinxactErrlogSettingsConfig.from_dict(finxact_errlog_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


