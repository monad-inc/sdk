# CloudwatchSettingsConfig

AWS Cloudwatch settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**ingestion_lag_seconds** | **int** | Hold-back window in seconds. Events whose producer timestamp is newer than (now - IngestionLagSeconds) are skipped this poll and emitted on a later one, once CloudWatch has had time to ingest any late-arriving peers at that timestamp. Sets a lower bound on end-to-end latency but eliminates cursor-jump data loss on late arrivals within the window. See the \&quot;Lag Time\&quot; section of the input&#39;s docs for how to size this. | [optional] 
**log_group_name_prefix** | **str** | Value to filter log groups whose name starts with the provided prefix. | [optional] 
**region** | **str** | The AWS region where Cloudwatch is enabled. | 
**role_arn** | **str** | The ARN of the IAM role to assume for accessing Cloudwatch. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.cloudwatch_settings_config import CloudwatchSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CloudwatchSettingsConfig from a JSON string
cloudwatch_settings_config_instance = CloudwatchSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(CloudwatchSettingsConfig.to_json())

# convert the object into a dict
cloudwatch_settings_config_dict = cloudwatch_settings_config_instance.to_dict()
# create an instance of CloudwatchSettingsConfig from a dict
cloudwatch_settings_config_from_dict = CloudwatchSettingsConfig.from_dict(cloudwatch_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


