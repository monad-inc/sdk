

# GithubDependabotAlertsSourceConfig

Scope for fetching alerts: enterprise, organization, or repository.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**enterprise** | [**GithubDependabotAlertsSourceEnterprise**](GithubDependabotAlertsSourceEnterprise.md) |  |  [optional] |
|**organization** | [**GithubDependabotAlertsSourceOrg**](GithubDependabotAlertsSourceOrg.md) |  |  [optional] |
|**repository** | [**GithubDependabotAlertsSourceRepo**](GithubDependabotAlertsSourceRepo.md) |  |  [optional] |
|**sourceType** | [**SourceTypeEnum**](#SourceTypeEnum) |  |  |



## Enum: SourceTypeEnum

| Name | Value |
|---- | -----|
| REPOSITORY | &quot;repository&quot; |
| ORGANIZATION | &quot;organization&quot; |
| ENTERPRISE | &quot;enterprise&quot; |



