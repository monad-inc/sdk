# OracleOciLogsSettingsConfig

Oracle OCI Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. Unset starts from when the input is created. | [optional] 
**compartment_ocid** | **str** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**fingerprint** | **str** | Fingerprint of the uploaded API signing key. | 
**ingestion_delay** | **int** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. | [optional] 
**log_group_ocid** | **str** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. | [optional] 
**log_ocid** | **str** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. | [optional] 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key_passphrase** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**query_filter** | **str** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**region** | **str** | OCI region identifier the Logging Search endpoint is resolved from. | 
**tenancy_ocid** | **str** | OCID of the tenancy the API signing key belongs to. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**user_ocid** | **str** | OCID of the API user the signing key is registered against. | 

## Example

```python
from monad.models.oracle_oci_logs_settings_config import OracleOciLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OracleOciLogsSettingsConfig from a JSON string
oracle_oci_logs_settings_config_instance = OracleOciLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(OracleOciLogsSettingsConfig.to_json())

# convert the object into a dict
oracle_oci_logs_settings_config_dict = oracle_oci_logs_settings_config_instance.to_dict()
# create an instance of OracleOciLogsSettingsConfig from a dict
oracle_oci_logs_settings_config_from_dict = OracleOciLogsSettingsConfig.from_dict(oracle_oci_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


