

# OpenaiComplianceLogsSourceConfig

Whether to collect logs for a ChatGPT Enterprise workspace or an API Platform organization.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**organization** | [**OpenaiComplianceLogsSourceOrganization**](OpenaiComplianceLogsSourceOrganization.md) |  |  [optional] |
|**sourceType** | [**SourceTypeEnum**](#SourceTypeEnum) |  |  |
|**workspace** | [**OpenaiComplianceLogsSourceWorkspace**](OpenaiComplianceLogsSourceWorkspace.md) |  |  [optional] |



## Enum: SourceTypeEnum

| Name | Value |
|---- | -----|
| WORKSPACE | &quot;workspace&quot; |
| ORGANIZATION | &quot;organization&quot; |



