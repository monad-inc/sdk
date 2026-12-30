# OracleOciAuditEventsSettingsConfig

Oracle OCI Audit events settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. OCI Audit retains events for one year. | [optional] 
**compartment_ocid** | **str** | OCID of the compartment whose _Audit log group is searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**event_types** | **List[str]** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. | 
**fingerprint** | **str** | Fingerprint of the uploaded API signing key. | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key_passphrase** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | OCI region identifier the Logging Search endpoint is resolved from. | 
**tenancy_ocid** | **str** | OCID of the tenancy the API signing key belongs to. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_ocid** | **str** | OCID of the API user the signing key is registered against. | 

## Example

```python
from monad.models.oracle_oci_audit_events_settings_config import OracleOciAuditEventsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OracleOciAuditEventsSettingsConfig from a JSON string
oracle_oci_audit_events_settings_config_instance = OracleOciAuditEventsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OracleOciAuditEventsSettingsConfig.to_json())

# convert the object into a dict
oracle_oci_audit_events_settings_config_dict = oracle_oci_audit_events_settings_config_instance.to_dict()
# create an instance of OracleOciAuditEventsSettingsConfig from a dict
oracle_oci_audit_events_settings_config_from_dict = OracleOciAuditEventsSettingsConfig.from_dict(oracle_oci_audit_events_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


