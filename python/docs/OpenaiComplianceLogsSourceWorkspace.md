# OpenaiComplianceLogsSourceWorkspace


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_types** | **List[str]** |  | 
**workspace_id** | **str** |  | 

## Example

```python
from monad.models.openai_compliance_logs_source_workspace import OpenaiComplianceLogsSourceWorkspace

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiComplianceLogsSourceWorkspace from a JSON string
openai_compliance_logs_source_workspace_instance = OpenaiComplianceLogsSourceWorkspace.from_json(json)
# print the JSON string representation of the object
print(OpenaiComplianceLogsSourceWorkspace.to_json())

# convert the object into a dict
openai_compliance_logs_source_workspace_dict = openai_compliance_logs_source_workspace_instance.to_dict()
# create an instance of OpenaiComplianceLogsSourceWorkspace from a dict
openai_compliance_logs_source_workspace_from_dict = OpenaiComplianceLogsSourceWorkspace.from_dict(openai_compliance_logs_source_workspace_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


