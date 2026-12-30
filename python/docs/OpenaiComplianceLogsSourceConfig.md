# OpenaiComplianceLogsSourceConfig

Whether to collect logs for a ChatGPT Enterprise workspace or an API Platform organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization** | [**OpenaiComplianceLogsSourceOrganization**](OpenaiComplianceLogsSourceOrganization.md) |  | [optional] 
**source_type** | **str** |  | 
**workspace** | [**OpenaiComplianceLogsSourceWorkspace**](OpenaiComplianceLogsSourceWorkspace.md) |  | [optional] 

## Example

```python
from monad.models.openai_compliance_logs_source_config import OpenaiComplianceLogsSourceConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiComplianceLogsSourceConfig from a JSON string
openai_compliance_logs_source_config_instance = OpenaiComplianceLogsSourceConfig.from_json(json)
# print the JSON string representation of the object
print(OpenaiComplianceLogsSourceConfig.to_json())

# convert the object into a dict
openai_compliance_logs_source_config_dict = openai_compliance_logs_source_config_instance.to_dict()
# create an instance of OpenaiComplianceLogsSourceConfig from a dict
openai_compliance_logs_source_config_from_dict = OpenaiComplianceLogsSourceConfig.from_dict(openai_compliance_logs_source_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


