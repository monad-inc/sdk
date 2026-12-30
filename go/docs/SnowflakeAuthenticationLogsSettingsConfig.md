# SnowflakeAuthenticationLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Account** | **string** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. | 
**AuthType** | **string** | Authentication type: \&quot;password\&quot; or \&quot;private key\&quot; | 
**Cron** | **string** | Cron string for scheduling the ingest of your input | 
**Role** | **string** | The name of the Role your service account was granted which can access the target data. | 
**Source** | [**SnowflakeAuthenticationLogsSource**](SnowflakeAuthenticationLogsSource.md) |  | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**User** | **string** | The username of the Snowflake account used to establish the connection. | 
**Warehouse** | **string** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. | 

## Methods

### NewSnowflakeAuthenticationLogsSettingsConfig

`func NewSnowflakeAuthenticationLogsSettingsConfig(account string, authType string, cron string, role string, source SnowflakeAuthenticationLogsSource, user string, warehouse string, ) *SnowflakeAuthenticationLogsSettingsConfig`

NewSnowflakeAuthenticationLogsSettingsConfig instantiates a new SnowflakeAuthenticationLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSnowflakeAuthenticationLogsSettingsConfigWithDefaults

`func NewSnowflakeAuthenticationLogsSettingsConfigWithDefaults() *SnowflakeAuthenticationLogsSettingsConfig`

NewSnowflakeAuthenticationLogsSettingsConfigWithDefaults instantiates a new SnowflakeAuthenticationLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccount

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetAccount() string`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetAccountOk() (*string, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetAccount(v string)`

SetAccount sets Account field to given value.


### GetAuthType

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetCron

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetCron(v string)`

SetCron sets Cron field to given value.


### GetRole

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetRole(v string)`

SetRole sets Role field to given value.


### GetSource

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetSource() SnowflakeAuthenticationLogsSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetSourceOk() (*SnowflakeAuthenticationLogsSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetSource(v SnowflakeAuthenticationLogsSource)`

SetSource sets Source field to given value.


### GetUseSyntheticData

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *SnowflakeAuthenticationLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUser

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetUser(v string)`

SetUser sets User field to given value.


### GetWarehouse

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetWarehouse() string`

GetWarehouse returns the Warehouse field if non-nil, zero value otherwise.

### GetWarehouseOk

`func (o *SnowflakeAuthenticationLogsSettingsConfig) GetWarehouseOk() (*string, bool)`

GetWarehouseOk returns a tuple with the Warehouse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouse

`func (o *SnowflakeAuthenticationLogsSettingsConfig) SetWarehouse(v string)`

SetWarehouse sets Warehouse field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


