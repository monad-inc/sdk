# FinxactMsgrqMsgrsSettingsConfig

Finxact msgRq/msgRs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from on the first sync. Subsequent syncs are incremental via the timestamp cursor. If empty, the cursor defaults to time.Now() and no past records are fetched. | [optional] 
**client_id** | **str** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**fetch_responses** | **bool** | When true, for each msgRq record the input issues a follow-up GET /model/v1/msgRs/{_Id} and attaches the response payload as an embedded \&quot;msgRs\&quot; field on the emitted record. Defaults to false | [optional] 
**pool** | **str** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**tenant** | **str** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_roles** | **List[str]** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 

## Example

```python
from monad.models.finxact_msgrq_msgrs_settings_config import FinxactMsgrqMsgrsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of FinxactMsgrqMsgrsSettingsConfig from a JSON string
finxact_msgrq_msgrs_settings_config_instance = FinxactMsgrqMsgrsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(FinxactMsgrqMsgrsSettingsConfig.to_json())

# convert the object into a dict
finxact_msgrq_msgrs_settings_config_dict = finxact_msgrq_msgrs_settings_config_instance.to_dict()
# create an instance of FinxactMsgrqMsgrsSettingsConfig from a dict
finxact_msgrq_msgrs_settings_config_from_dict = FinxactMsgrqMsgrsSettingsConfig.from_dict(finxact_msgrq_msgrs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


