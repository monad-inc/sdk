# FinxactLoginEventsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from on the first sync. Subsequent syncs are incremental via the eventDtm cursor. If empty, the cursor defaults to time.Now() and no past records are fetched. | [optional] 
**ClientId** | **string** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Pool** | Pointer to **string** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**RecordType** | **string** |  | 
**Tenant** | **string** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserRoles** | **[]string** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 

## Methods

### NewFinxactLoginEventsSettingsConfig

`func NewFinxactLoginEventsSettingsConfig(clientId string, clientSecret ModelsSecret, recordType string, tenant string, userRoles []string, ) *FinxactLoginEventsSettingsConfig`

NewFinxactLoginEventsSettingsConfig instantiates a new FinxactLoginEventsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFinxactLoginEventsSettingsConfigWithDefaults

`func NewFinxactLoginEventsSettingsConfigWithDefaults() *FinxactLoginEventsSettingsConfig`

NewFinxactLoginEventsSettingsConfigWithDefaults instantiates a new FinxactLoginEventsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *FinxactLoginEventsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *FinxactLoginEventsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *FinxactLoginEventsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *FinxactLoginEventsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *FinxactLoginEventsSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *FinxactLoginEventsSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *FinxactLoginEventsSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *FinxactLoginEventsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *FinxactLoginEventsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *FinxactLoginEventsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetPool

`func (o *FinxactLoginEventsSettingsConfig) GetPool() string`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *FinxactLoginEventsSettingsConfig) GetPoolOk() (*string, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *FinxactLoginEventsSettingsConfig) SetPool(v string)`

SetPool sets Pool field to given value.

### HasPool

`func (o *FinxactLoginEventsSettingsConfig) HasPool() bool`

HasPool returns a boolean if a field has been set.

### GetRecordType

`func (o *FinxactLoginEventsSettingsConfig) GetRecordType() string`

GetRecordType returns the RecordType field if non-nil, zero value otherwise.

### GetRecordTypeOk

`func (o *FinxactLoginEventsSettingsConfig) GetRecordTypeOk() (*string, bool)`

GetRecordTypeOk returns a tuple with the RecordType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordType

`func (o *FinxactLoginEventsSettingsConfig) SetRecordType(v string)`

SetRecordType sets RecordType field to given value.


### GetTenant

`func (o *FinxactLoginEventsSettingsConfig) GetTenant() string`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *FinxactLoginEventsSettingsConfig) GetTenantOk() (*string, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *FinxactLoginEventsSettingsConfig) SetTenant(v string)`

SetTenant sets Tenant field to given value.


### GetUseSyntheticData

`func (o *FinxactLoginEventsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *FinxactLoginEventsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *FinxactLoginEventsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *FinxactLoginEventsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserRoles

`func (o *FinxactLoginEventsSettingsConfig) GetUserRoles() []string`

GetUserRoles returns the UserRoles field if non-nil, zero value otherwise.

### GetUserRolesOk

`func (o *FinxactLoginEventsSettingsConfig) GetUserRolesOk() (*[]string, bool)`

GetUserRolesOk returns a tuple with the UserRoles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserRoles

`func (o *FinxactLoginEventsSettingsConfig) SetUserRoles(v []string)`

SetUserRoles sets UserRoles field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


