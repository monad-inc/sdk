# FinxactMsgrqMsgrsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from on the first sync. Subsequent syncs are incremental via the timestamp cursor. If empty, the cursor defaults to time.Now() and no past records are fetched. | [optional] 
**ClientId** | **string** | Tenant API client_id, sent as the \&quot;client_id\&quot; request header. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**FetchResponses** | Pointer to **bool** | When true, for each msgRq record the input issues a follow-up GET /model/v1/msgRs/{_Id} and attaches the response payload as an embedded \&quot;msgRs\&quot; field on the emitted record. Defaults to false | [optional] 
**Pool** | Pointer to **string** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**Tenant** | **string** | Finxact tenant subdomain (e.g. \&quot;acmebank\&quot;). Combined with the optional environment pool to form the base URL: https://&lt;tenant&gt;[.&lt;pool&gt;].finxact.io | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**UserRoles** | **[]string** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 

## Methods

### NewFinxactMsgrqMsgrsSettingsConfig

`func NewFinxactMsgrqMsgrsSettingsConfig(clientId string, clientSecret ModelsSecret, tenant string, userRoles []string, ) *FinxactMsgrqMsgrsSettingsConfig`

NewFinxactMsgrqMsgrsSettingsConfig instantiates a new FinxactMsgrqMsgrsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFinxactMsgrqMsgrsSettingsConfigWithDefaults

`func NewFinxactMsgrqMsgrsSettingsConfigWithDefaults() *FinxactMsgrqMsgrsSettingsConfig`

NewFinxactMsgrqMsgrsSettingsConfigWithDefaults instantiates a new FinxactMsgrqMsgrsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBackfillStartTime

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *FinxactMsgrqMsgrsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetClientId

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetFetchResponses

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetFetchResponses() bool`

GetFetchResponses returns the FetchResponses field if non-nil, zero value otherwise.

### GetFetchResponsesOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetFetchResponsesOk() (*bool, bool)`

GetFetchResponsesOk returns a tuple with the FetchResponses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchResponses

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetFetchResponses(v bool)`

SetFetchResponses sets FetchResponses field to given value.

### HasFetchResponses

`func (o *FinxactMsgrqMsgrsSettingsConfig) HasFetchResponses() bool`

HasFetchResponses returns a boolean if a field has been set.

### GetPool

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetPool() string`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetPoolOk() (*string, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetPool(v string)`

SetPool sets Pool field to given value.

### HasPool

`func (o *FinxactMsgrqMsgrsSettingsConfig) HasPool() bool`

HasPool returns a boolean if a field has been set.

### GetTenant

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetTenant() string`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetTenantOk() (*string, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetTenant(v string)`

SetTenant sets Tenant field to given value.


### GetUseSyntheticData

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *FinxactMsgrqMsgrsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetUserRoles

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetUserRoles() []string`

GetUserRoles returns the UserRoles field if non-nil, zero value otherwise.

### GetUserRolesOk

`func (o *FinxactMsgrqMsgrsSettingsConfig) GetUserRolesOk() (*[]string, bool)`

GetUserRolesOk returns a tuple with the UserRoles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserRoles

`func (o *FinxactMsgrqMsgrsSettingsConfig) SetUserRoles(v []string)`

SetUserRoles sets UserRoles field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


