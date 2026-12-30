# CloudwatchLogsStreamSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.cloudwatch_logs_stream_settings import CloudwatchLogsStreamSettings

# TODO update the JSON string below
json = "{}"
# create an instance of CloudwatchLogsStreamSettings from a JSON string
cloudwatch_logs_stream_settings_instance = CloudwatchLogsStreamSettings.from_json(json)
# print the JSON string representation of the object
print(CloudwatchLogsStreamSettings.to_json())

# convert the object into a dict
cloudwatch_logs_stream_settings_dict = cloudwatch_logs_stream_settings_instance.to_dict()
# create an instance of CloudwatchLogsStreamSettings from a dict
cloudwatch_logs_stream_settings_from_dict = CloudwatchLogsStreamSettings.from_dict(cloudwatch_logs_stream_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


