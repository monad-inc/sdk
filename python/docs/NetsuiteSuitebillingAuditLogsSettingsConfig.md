# NetsuiteSuitebillingAuditLogsSettingsConfig

NetSuite SuiteBilling Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** | NetSuite account ID / realm (e.g. \&quot;1234567\&quot; or \&quot;1234567_SB1\&quot; for a sandbox). Used to build the per-account SuiteTalk host (https://&lt;account&gt;.suitetalk.api.netsuite.com). | 
**backfill_start_time** | **str** | Date to start fetching data from in RFC 3339 format. If not specified, the first sync starts from now; all syncs thereafter are incremental. | [optional] 
**certificate_id** | **str** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. | 
**record_type_ids** | **List[str]** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to NetSuite. | [optional] 

## Example

```python
from monad.models.netsuite_suitebilling_audit_logs_settings_config import NetsuiteSuitebillingAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of NetsuiteSuitebillingAuditLogsSettingsConfig from a JSON string
netsuite_suitebilling_audit_logs_settings_config_instance = NetsuiteSuitebillingAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(NetsuiteSuitebillingAuditLogsSettingsConfig.to_json())

# convert the object into a dict
netsuite_suitebilling_audit_logs_settings_config_dict = netsuite_suitebilling_audit_logs_settings_config_instance.to_dict()
# create an instance of NetsuiteSuitebillingAuditLogsSettingsConfig from a dict
netsuite_suitebilling_audit_logs_settings_config_from_dict = NetsuiteSuitebillingAuditLogsSettingsConfig.from_dict(netsuite_suitebilling_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


