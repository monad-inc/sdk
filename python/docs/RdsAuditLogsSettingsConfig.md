# RdsAuditLogsSettingsConfig

AWS RDS Audit Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, fetches from the beginning of available logs. | [optional] 
**db_instance_identifier** | **str** | Identifier of a specific RDS DB instance to scope ingestion. | 
**region** | **str** | The AWS region where the RDS instances are deployed. | 
**role_arn** | **str** | The ARN of the IAM role to assume for accessing RDS and CloudWatch Logs. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.rds_audit_logs_settings_config import RdsAuditLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of RdsAuditLogsSettingsConfig from a JSON string
rds_audit_logs_settings_config_instance = RdsAuditLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(RdsAuditLogsSettingsConfig.to_json())

# convert the object into a dict
rds_audit_logs_settings_config_dict = rds_audit_logs_settings_config_instance.to_dict()
# create an instance of RdsAuditLogsSettingsConfig from a dict
rds_audit_logs_settings_config_from_dict = RdsAuditLogsSettingsConfig.from_dict(rds_audit_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


