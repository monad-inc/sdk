# GithubDependabotAlertsSourceConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enterprise** | Pointer to [**GithubDependabotAlertsSourceEnterprise**](GithubDependabotAlertsSourceEnterprise.md) |  | [optional] 
**Organization** | Pointer to [**GithubDependabotAlertsSourceOrg**](GithubDependabotAlertsSourceOrg.md) |  | [optional] 
**Repository** | Pointer to [**GithubDependabotAlertsSourceRepo**](GithubDependabotAlertsSourceRepo.md) |  | [optional] 
**SourceType** | **string** |  | 

## Methods

### NewGithubDependabotAlertsSourceConfig

`func NewGithubDependabotAlertsSourceConfig(sourceType string, ) *GithubDependabotAlertsSourceConfig`

NewGithubDependabotAlertsSourceConfig instantiates a new GithubDependabotAlertsSourceConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGithubDependabotAlertsSourceConfigWithDefaults

`func NewGithubDependabotAlertsSourceConfigWithDefaults() *GithubDependabotAlertsSourceConfig`

NewGithubDependabotAlertsSourceConfigWithDefaults instantiates a new GithubDependabotAlertsSourceConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnterprise

`func (o *GithubDependabotAlertsSourceConfig) GetEnterprise() GithubDependabotAlertsSourceEnterprise`

GetEnterprise returns the Enterprise field if non-nil, zero value otherwise.

### GetEnterpriseOk

`func (o *GithubDependabotAlertsSourceConfig) GetEnterpriseOk() (*GithubDependabotAlertsSourceEnterprise, bool)`

GetEnterpriseOk returns a tuple with the Enterprise field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnterprise

`func (o *GithubDependabotAlertsSourceConfig) SetEnterprise(v GithubDependabotAlertsSourceEnterprise)`

SetEnterprise sets Enterprise field to given value.

### HasEnterprise

`func (o *GithubDependabotAlertsSourceConfig) HasEnterprise() bool`

HasEnterprise returns a boolean if a field has been set.

### GetOrganization

`func (o *GithubDependabotAlertsSourceConfig) GetOrganization() GithubDependabotAlertsSourceOrg`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *GithubDependabotAlertsSourceConfig) GetOrganizationOk() (*GithubDependabotAlertsSourceOrg, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *GithubDependabotAlertsSourceConfig) SetOrganization(v GithubDependabotAlertsSourceOrg)`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *GithubDependabotAlertsSourceConfig) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### GetRepository

`func (o *GithubDependabotAlertsSourceConfig) GetRepository() GithubDependabotAlertsSourceRepo`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *GithubDependabotAlertsSourceConfig) GetRepositoryOk() (*GithubDependabotAlertsSourceRepo, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *GithubDependabotAlertsSourceConfig) SetRepository(v GithubDependabotAlertsSourceRepo)`

SetRepository sets Repository field to given value.

### HasRepository

`func (o *GithubDependabotAlertsSourceConfig) HasRepository() bool`

HasRepository returns a boolean if a field has been set.

### GetSourceType

`func (o *GithubDependabotAlertsSourceConfig) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *GithubDependabotAlertsSourceConfig) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *GithubDependabotAlertsSourceConfig) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


