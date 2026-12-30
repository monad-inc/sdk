# RunzeroVulnerabilitiesSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**organization_id** | **str** |  | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** |  | [optional] 

## Example

```python
from monad.models.runzero_vulnerabilities_settings import RunzeroVulnerabilitiesSettings

# TODO update the JSON string below
json = "{}"
# create an instance of RunzeroVulnerabilitiesSettings from a JSON string
runzero_vulnerabilities_settings_instance = RunzeroVulnerabilitiesSettings.from_json(json)
# print the JSON string representation of the object
print(RunzeroVulnerabilitiesSettings.to_json())

# convert the object into a dict
runzero_vulnerabilities_settings_dict = runzero_vulnerabilities_settings_instance.to_dict()
# create an instance of RunzeroVulnerabilitiesSettings from a dict
runzero_vulnerabilities_settings_from_dict = RunzeroVulnerabilitiesSettings.from_dict(runzero_vulnerabilities_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


