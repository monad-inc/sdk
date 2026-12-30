# RunzeroFindingsSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**cron** | **str** |  | [optional] 
**organization_id** | **str** |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.runzero_findings_settings import RunzeroFindingsSettings

# TODO update the JSON string below
json = "{}"
# create an instance of RunzeroFindingsSettings from a JSON string
runzero_findings_settings_instance = RunzeroFindingsSettings.from_json(json)
# print the JSON string representation of the object
print(RunzeroFindingsSettings.to_json())

# convert the object into a dict
runzero_findings_settings_dict = runzero_findings_settings_instance.to_dict()
# create an instance of RunzeroFindingsSettings from a dict
runzero_findings_settings_from_dict = RunzeroFindingsSettings.from_dict(runzero_findings_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


