# OpenaiComplianceLogsSourceOrganization


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_types** | **List[str]** |  | 
**organization_id** | **str** |  | 

## Example

```python
from monad.models.openai_compliance_logs_source_organization import OpenaiComplianceLogsSourceOrganization

# TODO update the JSON string below
json = "{}"
# create an instance of OpenaiComplianceLogsSourceOrganization from a JSON string
openai_compliance_logs_source_organization_instance = OpenaiComplianceLogsSourceOrganization.from_json(json)
# print the JSON string representation of the object
print(OpenaiComplianceLogsSourceOrganization.to_json())

# convert the object into a dict
openai_compliance_logs_source_organization_dict = openai_compliance_logs_source_organization_instance.to_dict()
# create an instance of OpenaiComplianceLogsSourceOrganization from a dict
openai_compliance_logs_source_organization_from_dict = OpenaiComplianceLogsSourceOrganization.from_dict(openai_compliance_logs_source_organization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


