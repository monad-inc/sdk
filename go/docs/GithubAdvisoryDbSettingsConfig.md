# GithubAdvisoryDbSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RepoPath** | Pointer to **string** |  | [optional] 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewGithubAdvisoryDbSettingsConfig

`func NewGithubAdvisoryDbSettingsConfig() *GithubAdvisoryDbSettingsConfig`

NewGithubAdvisoryDbSettingsConfig instantiates a new GithubAdvisoryDbSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGithubAdvisoryDbSettingsConfigWithDefaults

`func NewGithubAdvisoryDbSettingsConfigWithDefaults() *GithubAdvisoryDbSettingsConfig`

NewGithubAdvisoryDbSettingsConfigWithDefaults instantiates a new GithubAdvisoryDbSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRepoPath

`func (o *GithubAdvisoryDbSettingsConfig) GetRepoPath() string`

GetRepoPath returns the RepoPath field if non-nil, zero value otherwise.

### GetRepoPathOk

`func (o *GithubAdvisoryDbSettingsConfig) GetRepoPathOk() (*string, bool)`

GetRepoPathOk returns a tuple with the RepoPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoPath

`func (o *GithubAdvisoryDbSettingsConfig) SetRepoPath(v string)`

SetRepoPath sets RepoPath field to given value.

### HasRepoPath

`func (o *GithubAdvisoryDbSettingsConfig) HasRepoPath() bool`

HasRepoPath returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *GithubAdvisoryDbSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *GithubAdvisoryDbSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *GithubAdvisoryDbSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *GithubAdvisoryDbSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


