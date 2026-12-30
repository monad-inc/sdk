# GithubActionsWorkflowLogsSettingsConfig

GitHub Actions Workflow Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**GithubActionsWorkflowLogsAuthConfig**](GithubActionsWorkflowLogsAuthConfig.md) |  | [optional] 
**backfill_start_time** | **str** | Date to start fetching log data from (RFC3339). Defaults to the current time on first sync. Captures runs whose updated_at is after this time, subject to MaxJobExecutionHours — runs whose duration exceeds that configured cap may be missed near the backfill boundary. Values older than 30 days are silently clipped to a 30-day lookback cap (a safety bound, tighter than GitHub&#39;s ~90-day log retention). | [optional] 
**max_job_execution_hours** | **int** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. | [optional] 
**owner** | **str** | The owner of the repository (user or organization). | 
**repo** | **str** | The name of the repository. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.github_actions_workflow_logs_settings_config import GithubActionsWorkflowLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of GithubActionsWorkflowLogsSettingsConfig from a JSON string
github_actions_workflow_logs_settings_config_instance = GithubActionsWorkflowLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(GithubActionsWorkflowLogsSettingsConfig.to_json())

# convert the object into a dict
github_actions_workflow_logs_settings_config_dict = github_actions_workflow_logs_settings_config_instance.to_dict()
# create an instance of GithubActionsWorkflowLogsSettingsConfig from a dict
github_actions_workflow_logs_settings_config_from_dict = GithubActionsWorkflowLogsSettingsConfig.from_dict(github_actions_workflow_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


